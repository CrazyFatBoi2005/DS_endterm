# Шпаргалка для защиты: Campus Wallet

RUN_ID: `CWFB-PLAXINSTAVR07-RUN01` · тег `final-release` · коммит `0aa7dfc`

Сценарий идёт по разделу ТЗ «Live demonstration script» (10 минут). Все команды запускать в папке проекта:

```bash
cd ~/Development/DS
```

---

## 0. За 5 минут до защиты

```bash
set -a && source .env && set +a
docker compose --profile cluster up -d
```

Подождать 1 минуту, потом проверить:

```bash
docker compose ps
curl http://localhost:8000/health
```

Должно быть 7 сервисов `Up`, а `/health` должен вернуть `ok` и RUN_ID.

Заранее открыть во вкладках браузера:
- http://localhost:15433: YugabyteDB UI, раздел Nodes
- http://localhost:9001: MinIO console
- папку `evidence/` со скринами B6

Для каждого показа нужен **новый** ключ платежа, иначе сервер вернёт старый перевод:

```bash
export DEMO=$(date +%H%M%S)
```

---

## 1 минута: RUN_ID, коммит, архитектура, здоровье

```bash
git log -1 --oneline && git describe --tags
docker compose ps
curl http://localhost:8000/health
```

**Что сказать:**
- Клиент обращается к FastAPI.
- FastAPI хранит счета, переводы, ledger и каталог файлов в YugabyteDB. Это 3 узла, у каждой записи 3 копии (RF3).
- Файлы и чеки лежат в MinIO. MinIO — это локальное хранилище, которое понимает протокол S3.
- Два backup worker копируют файлы в `backups/` и сверяют SHA-256.
- Всё запускается одним `docker compose --profile cluster up`.

---

## 2 минуты: счета, перевод, балансы, 2 записи ledger

```bash
A=$(curl -s -X POST http://localhost:8000/accounts -H "X-Admin-Token: $ADMIN_TOKEN" -H 'Content-Type: application/json' -d '{"owner_name":"DemoAlice-'$DEMO'","initial_balance":"1000.00"}' | jq -r .account_id); echo $A
B=$(curl -s -X POST http://localhost:8000/accounts -H "X-Admin-Token: $ADMIN_TOKEN" -H 'Content-Type: application/json' -d '{"owner_name":"DemoBob-'$DEMO'","initial_balance":"100.00"}' | jq -r .account_id); echo $B
```

```bash
curl -s -X POST http://localhost:8000/transfers -H "X-Admin-Token: $ADMIN_TOKEN" -H "Idempotency-Key: demo-$DEMO" -H 'Content-Type: application/json' -d '{"from_account":"'$A'","to_account":"'$B'","amount":"25.00"}' | tee /tmp/demo-transfer.json | jq
T=$(jq -r .transfer_id /tmp/demo-transfer.json); F=$(jq -r .receipt.file_id /tmp/demo-transfer.json); echo $T $F
```

```bash
curl -s http://localhost:8000/accounts | jq '.[] | select(.owner_name | endswith("'$DEMO'"))'
curl -s http://localhost:8000/ledger/$T | jq
```

**Что сказать:** у DemoAlice стало 975, у DemoBob 125. В ledger одна запись `DEBIT` и одна `CREDIT` по 25. `main.py` делает всё это в одной транзакции:
1. блокирует обе строки счетов (`FOR UPDATE`) в одном и том же порядке, по `account_id`;
2. проверяет баланс;
3. меняет оба баланса;
4. пишет перевод, 2 записи ledger и запись чека `PENDING`.

Если что-то падает, откатывается всё (rollback).

---

## 1 минута: тот же ключ ещё раз, дубля нет

```bash
curl -s -w '\nHTTP %{http_code}\n' -X POST http://localhost:8000/transfers -H "X-Admin-Token: $ADMIN_TOKEN" -H "Idempotency-Key: demo-$DEMO" -H 'Content-Type: application/json' -d '{"from_account":"'$A'","to_account":"'$B'","amount":"25.00"}'
curl -s http://localhost:8000/ledger/$T | jq length
```

**Что сказать:** вернулся тот же `transfer_id` и код **200**, а не 201. В ledger по-прежнему 2 записи.

Гонку за последние 100 кредитов показать из `evidence/B3-race-last-100.txt`: один запрос получил 201, второй 409 `Insufficient balance`, у Poor осталось 20, а не −60.

---

## 2 минуты: чек, оригинал и копия в MinIO, хеши

```bash
sleep 3; curl -s http://localhost:8000/files/$F | jq
aws s3 ls "s3://$S3_BUCKET/originals/$RUN_ID/receipts/" --endpoint-url http://localhost:9000 | tail -3
aws s3 ls "s3://$S3_BUCKET/backups/$RUN_ID/$F/" --endpoint-url http://localhost:9000
curl -s http://localhost:8000/files/$F/download/original | shasum -a 256
curl -s http://localhost:8000/files/$F/download/backup | shasum -a 256
curl -s http://localhost:8000/files/$F/download/original | jq
```

**Что сказать:**
- Статус чека `BACKED_UP`, задача бэкапа `VERIFIED`, хеши оригинала и копии одинаковые.
- Внутри чека: RUN_ID, transfer_id, отправитель, получатель, сумма и 2 записи ledger.
- Чек детерминированный: тот же перевод всегда даёт тот же ключ и то же содержимое. Если worker упадёт и сделает чек заново, второго перевода не будет.
- В `evidence/B8-compose-logs.txt` видно, что оба worker сгенерировали один и тот же чек с одинаковым хешем.

---

## 1 минута: удалить оригинал и восстановить из копии

```bash
docker compose exec -T api python scripts/simulate_loss.py "originals/$RUN_ID/receipts/$T.json"
curl -s -X POST http://localhost:8000/files/$F/restore -H "X-Admin-Token: $ADMIN_TOKEN" | jq
curl -s http://localhost:8000/files/$F/download/backup | shasum -a 256
curl -s http://localhost:8000/files/$F/download/restored | shasum -a 256
```

**Что сказать:** удаляем только оригинал, копию никогда. Восстановление копирует проверенную копию в `restored/` и ещё раз сверяет SHA-256 с каталогом.

---

## 2 минуты: аренда worker'ов и падение узлов базы (по evidence)

Показывать файлы и скрины. Опыты занимают по несколько минут, поэтому вживую их не повторяем.

**Аренда, `evidence/B5-lease-recovery.txt`:**
1. worker-1 взял задачу: `RUNNING`, attempts 1;
2. worker-1 остановили;
3. через 15 секунд аренда истекла, и задачу забрал worker-2: attempts 2;
4. задача стала `VERIFIED`.

Почему в UPDATE при завершении стоит `worker_id`: если worker-1 «оживёт», он не сможет перезаписать результат worker-2, потому что задача уже не его.

**Raft, скрины `B6-ui-nodes-before.png` → `B6-ui-nodes-yb2-down.png` → `B6-ui-nodes-recovered.png`:**
- **1 узел упал** (`B6-one-node-down-load.txt`): 200 переводов, 0 ошибок, p95 вырос до ~1 с. Лидеры были 14/13/13, стали 20/0/20.
- **2 узла упали** (`B6-two-nodes-down-quorum-loss.txt`): перевод получил честный HTTP 500 и в базу не записался (0 строк).
- **Восстановление** (`B6-recovery.txt`, `B7-reconciliation.txt`): health ok, сумма денег 1200.00 и до, и после, неправильных переводов 0.

---

## 1 минута: нагрузка, ограничения, вклад

`evidence/B9-load-results.txt`, по 50 запросов на уровень, ошибок 0:

| Клиентов | Запросов/сек | p95 |
|---|---|---|
| 1 | 9.2 | 118 мс |
| 5 | 27.5 | 219 мс |
| 10 | 23.6 | 717 мс |

При 10 клиентах система уже не быстрее, чем при 5: все переводы идут от одного счёта и стоят в очереди за блокировкой его строки.

**Ограничения:**
- Все 3 узла на одном компьютере. Если он сломается, упадёт всё сразу.
- RF3 переживает падение 1 узла, но не 2.
- Запись в базу и загрузка чека в S3 не атомарны. Чек делает worker позже, но детерминированно.
- Workers стартуют раньше базы и несколько раз перезапускаются, пока она не поднимется.
- Docker volume — это не бэкап.

---

## Если спросят

**«Что такое Raft-лидер?»**
Таблица разбита на таблетки (tablets). У каждой таблетки 3 копии на разных узлах. Одна копия — лидер: она принимает запись и ждёт согласия большинства (2 из 3). Лидер свой у каждой таблетки, единого лидера на всю базу нет. `yb_servers()` показывает только состав кластера, лидеров видно в UI.

**«Почему при 2 упавших узлах ошибка?»**
Нет большинства: 1 из 3 меньше 2. Raft не может подтвердить запись, поэтому её отклоняет. Ложного успеха нет.

**«Зачем Idempotency-Key?»**
Если сеть повторит запрос, деньги не спишутся дважды. Сервер находит перевод по ключу и возвращает его же с кодом 200.

**«Как не уйти в минус при гонке?»**
`SELECT ... FOR UPDATE` блокирует строки счетов. Второй запрос ждёт и видит уже новый баланс. Блокировки ставятся в одном порядке (по `account_id`), поэтому не бывает взаимной блокировки (deadlock).

**«Что вы меняли в коде из ТЗ?»**
1. Повтор платежа отвечал 201, а тест ждал 200. Добавили `response.status_code = 200` в двух местах в `app/main.py`. Тест это поймал, теперь 6/6.
2. Новые volume'ы yb2 и yb3 принадлежали root, и база не могла в них писать. Один раз сделали `chown` на пользователя `yugabyte`.

**«Чем volume отличается от бэкапа?»**
Volume переживает пересоздание контейнера, но не потерю диска или `down -v`. Бэкап — это отдельная проверенная копия в `backups/`, плюс процедура восстановления.
