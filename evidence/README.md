# Подтверждающие материалы

RUN_ID: `CWFB-PLAXINSTAVR07-RUN01`

- [A1-minio-running.png](A1-minio-running.png) — `docker compose up -d minio` запустил контейнер `ds-minio-1`, а `docker compose ps minio` показал статус `Up` и порты 9000–9001. Снимок подтверждает запуск контейнера.
- [A1-minio-private-bucket.png](A1-minio-private-bucket.png) — консоль MinIO показывает пустой бакет `cwfb-plaxinstavr07-run01` с режимом доступа `PRIVATE`.
- [A2-yb1-startup-error.png](A2-yb1-startup-error.png) — первая попытка запуска: контейнер перезапускался, а повторная команда сообщила о занятом порте 5433. В логах был `PermissionError` для каталога данных. После остановки контейнера порт освободился. Исправили владельца тома на UID 10001 / GID 100, перезапустили узел и получили `yb1:5433 - accepting connections`.
- [A2-build-and-start.png](A2-build-and-start.png) — образы API и воркера собраны, четыре контейнера запущены. При первом запросе `/health` контейнер API ещё был в состоянии `starting`, а curl получил сброс соединения.
- Повторная проверка A2: все четыре сервиса в состоянии `Up`; `GET /health` вернул HTTP 200 с `status=ok` и `run_id=CWFB-PLAXINSTAVR07-RUN01`.
- [A2-health-ok.png](A2-health-ok.png) — ответ `GET /health` в терминале: `status=ok`, `run_id=CWFB-PLAXINSTAVR07-RUN01`.
- [A3-upload-and-verified-job.png](A3-upload-and-verified-job.png) — загружен `sample.txt` (54 байта), `file_id=12c0365b-a1dc-4621-bb2c-bb5b0bf15df8`. SHA-256 локального файла совпал с каталогом. Файл получил `BACKED_UP`, задание — `VERIFIED`, попыток 1. В логе есть ошибки сериализации при первоначальной инициализации схемы, затем успешный запуск воркера и запись `backup verified`.
- [A3-cli-env-error.png](A3-cli-env-error.png) — запуск AWS CLI без экспортированных ключей MinIO и S3_BUCKET завершился ошибками NoCredentials и Invalid bucket name. Резервная копия при этой попытке не скачалась.
- [A3-s3-checksums-match.png](A3-s3-checksums-match.png) — AWS CLI показал оригинал и резервную копию по 54 байта в закрытом бакете. Копия скачана из MinIO. SHA-256 обоих файлов: `9813629242b81f55f067a645b23f7c820fbf44ad92fffc2e9b9be23a0e1b053a`. Дополнительная локальная проверка `cmp` подтвердила побайтовое совпадение.
- [A4-original-deleted.png](A4-original-deleted.png) — скрипт simulate_loss.py удалил исходный объект originals/CWFB-PLAXINSTAVR07-RUN01/12c0365b-a1dc-4621-bb2c-bb5b0bf15df8/sample.txt. Последующий HeadObject вернул 404 Not Found.
- [A4-restore-byte-match.png](A4-restore-byte-match.png) — API вернул RESTORED для file_id=12c0365b-a1dc-4621-bb2c-bb5b0bf15df8. Восстановленный объект скачан из префикса restored/. SHA-256 исходника и восстановленного файла совпал, cmp завершился успешно, терминал вывел RESTORE TEST PASSED.
- [A5-integration-test-passed.png](A5-integration-test-passed.png) — файловый интеграционный тест `test_upload_backup_loss_and_restore` выполнен в контейнере API. Результат: `1 passed, 2 warnings in 3.39s`. Оба предупреждения — `DeprecationWarning` от botocore из-за использования `datetime.utcnow()`.
