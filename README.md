# AI Worker Service

This is the independent worker service for processing AI jobs. It runs separately from the main FastAPI backend and communicates via Redis queues.

## Architecture

- **Celery Worker**: Processes AI jobs asynchronously
- **Redis**: Message broker and result backend
- **MongoDB**: Job persistence and status updates
- **Redis Pub/Sub**: Real-time notifications to backend

## Setup

### Environment Variables

Copy `.env.example` to `.env` and configure:

```bash
cp .env.example .env
```

Key variables:
- `MONGODB_URL`: MongoDB connection string
- `REDIS_URL`: Redis connection string
- `CELERY_QUEUE_NAME`: Queue name (default: ai_jobs)
- `DEBUG`: Enable debug logging

### Local Development

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Start the worker:
```bash
python worker.py
```

### Docker

Build and run with Docker:
```bash
docker build -t ai-worker .
docker run --env-file .env ai-worker
```

### Docker Compose

The worker is included in the main docker-compose.yml:
```bash
cd ../ai-backend
docker-compose up celery-worker
```

## Job Processing

The worker processes jobs from the `ai_jobs` queue and:

1. Updates job status to "processing"
2. Performs AI generation (currently mocked)
3. Updates job status to "completed" or "failed"
4. Sends real-time notifications via Redis pub/sub

## Queue Configuration

- **Queue Name**: `ai_jobs` (configurable)
- **Concurrency**: 1 worker by default
- **Time Limits**: 90s soft, 120s hard
- **Retry Policy**: 3 retries with exponential backoff

## Monitoring

The worker sends task events that can be monitored via Celery's monitoring tools:

```bash
# Monitor active tasks
celery -A src.infrastructure.queue.celery_queue_service:celery_app inspect active

# Monitor worker stats
celery -A src.infrastructure.queue.celery_queue_service:celery_app inspect stats
```

## Development

The worker is designed to be completely independent from the backend:

- **No shared code**: All necessary files are copied to this directory
- **Separate dependencies**: Has its own requirements.txt
- **Independent deployment**: Can be deployed separately from the backend
- **Clean interfaces**: Communicates only via Redis queues and pub/sub