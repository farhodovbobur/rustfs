# RustFS

S3-compatible object storage server, ready to deploy with Docker.

## Requirements

- Docker
- Docker Compose

## Installation

### 1. Clone the repository

```bash
git clone <repository-url>
cd rustfs
```

### 2. Configure environment

```bash
cp .env.example .env
```

Open the `.env` file and update the values:

```env
RUSTFS_ACCESS_KEY=rustfsadmin
RUSTFS_SECRET_KEY=rustfsadmin

DOCKER_RUSTFS_PORT=9000
DOCKER_RUSTFS_CONSOLE_PORT=9001
```

| Variable | Description | Default |
|---|---|---|
| `RUSTFS_ACCESS_KEY` | Access key for S3 API | — |
| `RUSTFS_SECRET_KEY` | Secret key for S3 API | — |
| `DOCKER_RUSTFS_PORT` | S3 API port (host) | `9000` |
| `DOCKER_RUSTFS_CONSOLE_PORT` | Web console port (host) | `9001` |

### 3. Start the server

```bash
docker compose up -d
```

### 4. Verify

```bash
docker compose ps
```

## Ports

| Port | Description |
|---|---|
| `9000` | S3 API |
| `9001` | Web Console |

## Usage

### Web Console

Open in your browser: `http://localhost:9001`

Log in with the `RUSTFS_ACCESS_KEY` and `RUSTFS_SECRET_KEY` values from your `.env` file.

### S3 API

Endpoint: `http://localhost:9000`

Connect using AWS CLI:

```bash
aws configure
# AWS Access Key ID: rustfsadmin
# AWS Secret Access Key: rustfsadmin
# Default region: us-east-1

aws --endpoint-url http://localhost:9000 s3 ls
```

### Create a Bucket

After starting the server, open the Web Console at `http://localhost:9001`, log in, and create a new bucket to start storing objects.

## Data Storage

Data is stored in `./storage/s3/rustfs/`. Logs are located at `./storage/s3/rustfs/logs/`.

## Useful Commands

```bash
# Start
docker compose up -d

# Stop
docker compose down

# View logs
docker compose logs -f rustfs

# Restart
docker compose restart rustfs

# Check status
docker compose ps
```

## License

MIT License. See [LICENSE.txt](LICENSE.txt) for details.
