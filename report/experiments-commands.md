# Команды для повторения всех экспериментов

RUN_ID `CWFB-PLAXINSTAVR07-RUN01`. Все команды выполнять в папке проекта, в **одном и том же** окне терминала: переменные, которые задаются по ходу, нужны в следующих шагах.

```bash
cd ~/Development/DS
```

Нужны `docker`, `jq` и `aws` (AWS CLI, через него смотрим объекты в MinIO).

Каждый блок создаёт свои новые счета и ключи. Поэтому любой эксперимент можно повторять сколько угодно раз, и старые данные он не трогает.

---

## 0. Подготовка (один раз в каждом новом терминале)

```bash
set -a && source .env && set +a
export API=http://localhost:8000 TAG=$(date +%H%M%S)
```

`TAG` — это метка вида «время запуска». Она делает новые имена счетов и ключи платежей уникальными.

Запустить всю систему: 3 узла базы, MinIO, API и 2 workers.

```bash
docker compose --profile cluster up -d --build
docker compose ps
curl $API/health
```

Должно быть 7 сервисов `Up`, а `/health` должен вернуть `ok` и RUN_ID.

> **Если `yb2` или `yb3` в статусе `Restarting` и в логе `Permission denied`** (так бывает с новыми volume'ами), один раз выполнить:
> ```bash
> docker compose --profile cluster run --rm --no-deps --user root --entrypoint chown yb2 -R yugabyte /home/yugabyte/yb_data
> docker compose --profile cluster run --rm --no-deps --user root --entrypoint chown yb3 -R yugabyte /home/yugabyte/yb_data
> docker compose --profile cluster restart yb2 yb3
> ```

---

## A3–A4. Загрузка файла, бэкап, потеря и восстановление

```bash
printf 'Campus recovery evidence for %s %s\n' "$RUN_ID" "$TAG" > /tmp/sample-$TAG.txt
FILE_ID=$(curl -s -X POST "$API/files?owner_name=student-a" -H "X-Admin-Token: $ADMIN_TOKEN" -F "file=@/tmp/sample-$TAG.txt" | jq -r .file_id); echo $FILE_ID
sleep 3; curl -s $API/files/$FILE_ID | jq
```

Ожидаем: файл `BACKED_UP`, задача бэкапа `VERIFIED`.

```bash
ORIG_KEY="originals/$RUN_ID/$FILE_ID/sample-$TAG.txt"
docker compose exec -T api python scripts/simulate_loss.py "$ORIG_KEY"
curl -s -X POST $API/files/$FILE_ID/restore -H "X-Admin-Token: $ADMIN_TOKEN" | jq
curl -s $API/files/$FILE_ID/download/restored -o /tmp/restored-$TAG.txt
shasum -a 256 /tmp/sample-$TAG.txt /tmp/restored-$TAG.txt && cmp /tmp/sample-$TAG.txt /tmp/restored-$TAG.txt && echo IDENTICAL
```

Ожидаем: `RESTORED`, оба хеша одинаковые, `IDENTICAL`.

---

## B1. Кластер из 3 узлов

```bash
docker compose exec yb1 bin/ysqlsh -h yb1 -U yugabyte -d yugabyte -c 'SELECT host,port,node_type,cloud,region,zone FROM yb_servers() ORDER BY host;'
docker compose exec yb1 bin/yugabyted status --base_dir=/home/yugabyte/yb_data
grep ^DATABASE_URL .env
```

Ожидаем: 3 строки (yb1, yb2, yb3), `Replication Factor: 3`, а в `DATABASE_URL` перечислены все три узла.

---

## B2. Счета и первый перевод

```bash
ALICE=$(curl -s -X POST $API/accounts -H "X-Admin-Token: $ADMIN_TOKEN" -H 'Content-Type: application/json' -d '{"owner_name":"Alice-'$TAG'","initial_balance":"1000.00"}' | jq -r .account_id)
BOB=$(curl -s -X POST $API/accounts -H "X-Admin-Token: $ADMIN_TOKEN" -H 'Content-Type: application/json' -d '{"owner_name":"Bob-'$TAG'","initial_balance":"100.00"}' | jq -r .account_id)
echo $ALICE $BOB

curl -s -X POST $API/transfers -H "X-Admin-Token: $ADMIN_TOKEN" -H "Idempotency-Key: pay-$TAG" -H 'Content-Type: application/json' -d '{"from_account":"'$ALICE'","to_account":"'$BOB'","amount":"25.00"}' | tee /tmp/t-$TAG.json | jq
TRANSFER_ID=$(jq -r .transfer_id /tmp/t-$TAG.json); RECEIPT_ID=$(jq -r .receipt.file_id /tmp/t-$TAG.json)

curl -s $API/accounts | jq '.[] | select(.owner_name | endswith("'$TAG'"))'
curl -s $API/ledger/$TRANSFER_ID | jq
sleep 3; curl -s $API/transfers/$TRANSFER_ID | jq '{status, receipt: .receipt.status}'
```

Ожидаем: Alice 975.00, Bob 125.00. В ledger 1 `DEBIT` и 1 `CREDIT` по 25.00. Перевод `RECEIPT_READY`, чек `BACKED_UP`.

---

## B3. Повтор ключа и гонка за последние 100

**Повтор того же запроса:**

```bash
curl -s -w '\nHTTP %{http_code}\n' -X POST $API/transfers -H "X-Admin-Token: $ADMIN_TOKEN" -H "Idempotency-Key: pay-$TAG" -H 'Content-Type: application/json' -d '{"from_account":"'$ALICE'","to_account":"'$BOB'","amount":"25.00"}'
curl -s $API/ledger/$TRANSFER_ID | jq length
```

Ожидаем: тот же `transfer_id`, `HTTP 200`, в ledger по-прежнему 2 записи, балансы не изменились.

**Гонка:**

```bash
POOR=$(curl -s -X POST $API/accounts -H "X-Admin-Token: $ADMIN_TOKEN" -H 'Content-Type: application/json' -d '{"owner_name":"Poor-'$TAG'","initial_balance":"100.00"}' | jq -r .account_id)
R1=$(curl -s -X POST $API/accounts -H "X-Admin-Token: $ADMIN_TOKEN" -H 'Content-Type: application/json' -d '{"owner_name":"Receiver1-'$TAG'","initial_balance":"0.00"}' | jq -r .account_id)
R2=$(curl -s -X POST $API/accounts -H "X-Admin-Token: $ADMIN_TOKEN" -H 'Content-Type: application/json' -d '{"owner_name":"Receiver2-'$TAG'","initial_balance":"0.00"}' | jq -r .account_id)

curl -s -w ' HTTP %{http_code}\n' -X POST $API/transfers -H "X-Admin-Token: $ADMIN_TOKEN" -H "Idempotency-Key: race-A-$TAG" -H 'Content-Type: application/json' -d '{"from_account":"'$POOR'","to_account":"'$R1'","amount":"80.00"}' & \
curl -s -w ' HTTP %{http_code}\n' -X POST $API/transfers -H "X-Admin-Token: $ADMIN_TOKEN" -H "Idempotency-Key: race-B-$TAG" -H 'Content-Type: application/json' -d '{"from_account":"'$POOR'","to_account":"'$R2'","amount":"80.00"}' & wait

curl -s $API/accounts | jq '.[] | select(.owner_name | endswith("'$TAG'")) | {owner_name, balance}'
```

Ожидаем: один ответ `HTTP 201`, второй `HTTP 409 Insufficient balance`. У Poor 20.00, а не −60. У одного получателя 80.00, у другого 0.00.

---

## B4. Чек: оригинал, копия, хеши

```bash
curl -s $API/files/$RECEIPT_ID | jq
curl -s $API/files/$RECEIPT_ID/download/original | shasum -a 256
curl -s $API/files/$RECEIPT_ID/download/backup | shasum -a 256
curl -s $API/files/$RECEIPT_ID/download/original | jq
aws s3 ls "s3://$S3_BUCKET/backups/$RUN_ID/$RECEIPT_ID/" --endpoint-url http://localhost:9000
```

Ожидаем: хеши оригинала и копии одинаковые. Внутри чека есть RUN_ID, transfer_id, отправитель, получатель, сумма и 2 записи ledger.

---

## B5. Аренда: worker-1 падает, worker-2 подхватывает

**1. Включить задержку 10 секунд.** Важно перечитать `.env`, иначе Docker возьмёт старое значение из терминала.

```bash
sed -i '' 's/^WORKER_DELAY_SECONDS=.*/WORKER_DELAY_SECONDS=10/' .env
set -a && source .env && set +a && echo $WORKER_DELAY_SECONDS
docker compose --profile cluster up -d --force-recreate backup-worker-1 backup-worker-2
```

**2. Оставить работать только worker-1**, чтобы задачу гарантированно взял он. Подождать 20 секунд.

```bash
docker compose stop backup-worker-2 && docker compose start backup-worker-1
```

**3. Загрузить файл → worker-1 берёт задачу → включить worker-2 → «убить» worker-1:**

```bash
SQL='SELECT job_id,status,worker_id,attempts,lease_until FROM backup_jobs ORDER BY created_at DESC LIMIT 2;'
printf 'Lease test %s\n' "$TAG" > /tmp/lease-$TAG.txt
curl -s -X POST "$API/files?owner_name=lease-test" -H "X-Admin-Token: $ADMIN_TOKEN" -F "file=@/tmp/lease-$TAG.txt" && sleep 2 \
 && docker compose exec -T yb1 bin/ysqlsh -h yb1 -U yugabyte -d yugabyte -c "$SQL" \
 && docker compose start backup-worker-2 && docker compose stop backup-worker-1 \
 && docker compose exec -T yb1 bin/ysqlsh -h yb1 -U yugabyte -d yugabyte -c "$SQL"
```

Ожидаем: `RUNNING | worker-1 | 1`.

**4. Подождать 25 секунд**, потом:

```bash
docker compose exec -T yb1 bin/ysqlsh -h yb1 -U yugabyte -d yugabyte -c "$SQL"
docker compose logs --tail=10 backup-worker-2
```

Ожидаем: `VERIFIED | worker-2 | 2`. Если ещё видно `RUNNING | worker-2 | 2`, подождать 10 секунд и повторить. В логе должно быть `backup verified ... attempts=2`.

**5. Вернуть всё как было:**

```bash
sed -i '' 's/^WORKER_DELAY_SECONDS=.*/WORKER_DELAY_SECONDS=0/' .env
set -a && source .env && set +a
docker compose --profile cluster up -d --force-recreate backup-worker-1 backup-worker-2
```

---

## B6. Падение узлов базы (Raft)

Открыть http://localhost:15433 → **Nodes** и смотреть на колонку **Leader**. Узел помечается упавшим примерно через 60 секунд, поэтому после остановки нажимайте **Refresh**.

**Сумма денег ДО:**

```bash
TOTAL='SELECT run_id,sum(balance) AS total_balance FROM accounts GROUP BY run_id;'
docker compose exec -T yb1 bin/ysqlsh -h yb1 -U yugabyte -d yugabyte -c "$TOTAL"
```

**Опыт 1. Один узел падает под нагрузкой.** `< /dev/null` обязателен: без него терминал «замораживает» фоновую команду.

```bash
export SENDER_ID=$ALICE RECEIVER_ID=$BOB API_URL=http://localhost:8000 REQUEST_COUNT=200 CONCURRENCY=5
docker compose exec -T -e API_URL -e ADMIN_TOKEN -e SENDER_ID -e RECEIVER_ID -e REQUEST_COUNT -e CONCURRENCY api python scripts/load_transfers.py < /dev/null & sleep 2 && date -u && docker compose stop yb2 && date -u && wait
docker compose exec -T yb1 bin/ysqlsh -h yb1 -U yugabyte -d yugabyte -c 'SELECT host,port,node_type FROM yb_servers() ORDER BY host;'
```

Ожидаем: `errors: 0`, p95 вырос примерно до 1 с. В `yb_servers` остались yb1 и yb3. В UI у yb2 0 лидеров.

У Alice из B2 после первого перевода остаётся 975.00, на 200 переводов по 1.00 этого хватает. Если повторяете опыт много раз, создайте новых Alice и Bob (блок B2).

**Починить и подождать 1–2 минуты**, пока в UI все 3 не станут зелёными:

```bash
docker compose start yb2
```

**Опыт 2. Падают два узла:**

```bash
date -u && docker compose stop yb2 yb3 && date -u
date -u; curl -s -w ' HTTP %{http_code}\n' --max-time 30 -X POST $API/transfers -H "X-Admin-Token: $ADMIN_TOKEN" -H "Idempotency-Key: quorum-loss-$TAG" -H 'Content-Type: application/json' -d '{"from_account":"'$ALICE'","to_account":"'$BOB'","amount":"1.00"}'; date -u
```

Ожидаем: `HTTP 500` или `HTTP 000` (таймаут). Это честная ошибка, а не успех.

**Опыт 3. Восстановление.** Поднять оба узла и подождать 1–2 минуты:

```bash
docker compose start yb2 yb3
curl $API/health
docker compose exec -T yb1 bin/ysqlsh -h yb1 -U yugabyte -d yugabyte -c "$TOTAL"
docker compose exec -T yb1 bin/ysqlsh -h yb1 -U yugabyte -d yugabyte -c "SELECT transfer_id,status FROM transfers WHERE idempotency_key='quorum-loss-$TAG';"
```

Ожидаем: `ok`, сумма такая же, как ДО, и 0 строк: неудачный перевод не записался.

---

## B7. Сверка ledger и автотесты

```bash
docker compose exec -T yb1 bin/ysqlsh -h yb1 -U yugabyte -d yugabyte -c "SELECT t.transfer_id,count(*) AS entries, count(*) FILTER (WHERE l.direction='DEBIT') AS debits, count(*) FILTER (WHERE l.direction='CREDIT') AS credits, sum(CASE WHEN l.direction='DEBIT' THEN l.amount ELSE -l.amount END) AS net FROM transfers t JOIN ledger_entries l USING(transfer_id) GROUP BY t.transfer_id HAVING count(*)<>2 OR count(*) FILTER (WHERE l.direction='DEBIT')<>1 OR count(*) FILTER (WHERE l.direction='CREDIT')<>1 OR sum(CASE WHEN l.direction='DEBIT' THEN l.amount ELSE -l.amount END)<>0;"
docker compose exec api pytest -q tests/test_integration.py
```

Ожидаем: 0 строк (сломанных переводов нет) и `6 passed`.

---

## B9. Нагрузка: 1, 5 и 10 клиентов

```bash
export SENDER_ID=$ALICE RECEIVER_ID=$BOB API_URL=http://localhost:8000 REQUEST_COUNT=50
for C in 1 5 10; do echo "== CONCURRENCY=$C"; docker compose exec -T -e API_URL -e ADMIN_TOKEN -e SENDER_ID -e RECEIVER_ID -e REQUEST_COUNT -e CONCURRENCY=$C api python scripts/load_transfers.py < /dev/null; done
```

Ожидаем: в каждой строке `errors: 0`. При 5 клиентах запросов в секунду больше всего, при 10 растёт p95.

---

## B8. Развёртывание с нуля из тега

```bash
docker compose --profile cluster down
```

⚠️ Только `down`, **без `-v`**. Флаг `-v` удаляет все данные.

```bash
rm -rf ~/Development/cw-deploy
git clone https://github.com/CrazyFatBoi2005/DS_endterm.git ~/Development/cw-deploy && cd ~/Development/cw-deploy && git checkout final-release
cp ../DS/.env .env && echo 'COMPOSE_PROJECT_NAME=ds' >> .env
set -a && source .env && set +a && docker compose --profile cluster up -d --build
```

Подождать 1 минуту:

```bash
docker compose ps && curl http://localhost:8000/health && git rev-parse HEAD
docker volume ls | grep ds_
curl -s http://localhost:8000/accounts | jq length
```

Ожидаем: 7 сервисов, `ok`, коммит `0aa7dfc…`, 4 volume'а и старые счета на месте.

Дальше smoke-тесты: блоки **B2** (перевод) и **A3–A4** (бэкап и восстановление) из этого файла, запущенные в папке `cw-deploy`.

Вернуться к обычной работе:

```bash
docker compose --profile cluster down && cd ~/Development/DS && docker compose --profile cluster up -d
```
