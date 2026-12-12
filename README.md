# Лабораторная работа №10 — тестирование облачных data-сервисов

## Как запустить
```
pip install -r requirements.txt
python start_localstack.py        # LocalStack 3.8 в Docker
python cloud_client.py
python cloud_pipeline.py
python run_cloud_system.py
python -m pytest tests/ -v
```

## Тестируемые сервисы
S3 (bucket, загрузка/скачивание CSV, список файлов) и SQS (очереди, отправка/получение/удаление сообщений).

## Проблемы и решения
- `localstack:latest` требует токен — используется версия 3.8.
- Health check перенесен на `/_localstack/health`.
- `docker-compose` заменен на `docker compose`.
