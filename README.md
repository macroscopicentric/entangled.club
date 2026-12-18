# Entangled Club - Hometown Mastodon Instance

A customized Mastodon instance using Hometown, deployed on Fly.io at [entangled.club](https://entangled.club).

This setup uses:
- **Hometown** fork of Mastodon for enhanced features (most importantly: local-only toots)
- **Fly.io** for hosting with managed Postgres and Redis
- **nginx** reverse proxy for Rails + streaming server
- **Resend** for email delivery
- **Tigris** (via Fly) for object storage (media files)

Note: The docker-compose setup is for local development only. Production runs on Fly.io using the Dockerfile.

## Local Development with Docker Compose

The easiest way to run Entangled Club locally with HTTPS support using caddy:

### First time setup:
```bash
# 1. Copy the example environment file
cp .env.local.example .env.local

# 2. Generate secrets and add them to .env.local
echo "SECRET_KEY_BASE=$(openssl rand -hex 64)"
echo "OTP_SECRET=$(openssl rand -hex 64)"

# 3. Generate VAPID keys and add them to .env.local
docker run --rm ghcr.io/glitch-soc/mastodon:latest bundle exec rails mastodon:webpush:generate_vapid_key

# 4. Generate encryption keys and add them to .env.local
docker run --rm ghcr.io/glitch-soc/mastodon:latest bundle exec rails db:encryption:init

# 5. Clone hometown locally so we can include it in the image
git clone --depth 1 --branch v4.7.9+hometown-1.4.2 https://github.com/hometown-fork/hometown.git vendor/hometown

# 6. Build the image
docker build -t hometown-base:v4.7.9-1.4.2 vendor/hometown

# 5. Start all services
docker-compose up --build

# 6. If you want to see the timeline, trigger Sidekiq locally
docker compose exec mastodon bin/tootctl feeds build --all
```

### Subsequent runs:
```bash
docker-compose up --build
```

You can access the instance at https://localhost (you'll just need to accept the cert warning).

### Stop and cleanup:
```bash
docker-compose down
# To also remove data volumes:
docker-compose down -v
```

## Fly.io Deployment

### Prerequisites

1. **Create Fly.io resources:**
   ```bash
   # Create Postgres database (choose region first!)
   fly mpg create --name entangled-db --region iad --plan dev-256 --pg-major-version 16

   # Attach DB to app
   fly mpg attach <id> -a entangled-club --database mastodon --username mastodon

   # Create Redis via Upstash (disclaimer: Upstash was too expensive so I
   # now run this via a regular app machine in Fly. To take that approach,
   # create a new app instead and deploy redis/fly.toml to it.
   fly redis create --name entangled-club-redis --region iad
   ```

2. **Set up email delivery (Resend):**
   - Sign up at [resend.com](https://resend.com)
   - Add your domain and verify DNS
   - Get API key and set as `SMTP_PASSWORD` secret

3. **Set up object storage (Tigris):**
   ```bash
   fly storage create --name aged-wind-2023
   ```

### Required Secrets

Generate the cryptographic keys:

```bash
# Generate encryption keys
docker run --rm ghcr.io/glitch-soc/mastodon:latest bundle exec rails db:encryption:init

# Generate VAPID keys
docker run --rm ghcr.io/glitch-soc/mastodon:latest bundle exec rails mastodon:webpush:generate_vapid_key
```

Then set all secrets (see full list in Environment Variables section below):

```bash
fly secrets set SECRET_KEY_BASE=$(openssl rand -hex 64)
fly secrets set OTP_SECRET=$(openssl rand -hex 64)
# ... plus all the generated keys and service credentials
```

### Deploy

```bash
fly deploy
```

## Architecture

### Container Structure
- **nginx** (port 8080) - Reverse proxy and static file serving
- **Rails** (port 3000) - Main Mastodon web application
- **Streaming** (port 4000) - WebSocket server for real-time updates
- **Sidekiq** - Background job processing

## Environment Variables

### Required Secrets (for both local and production)

**Auto-attached by Fly.io:**
- `DATABASE_URL` - PostgreSQL connection string

**Set by hand:**
- `REDIS_URL` - Redis connection string

**Generated cryptographic keys:**
- `SECRET_KEY_BASE` - Rails secret key (`openssl rand -hex 64`)
- `OTP_SECRET` - Two-factor auth secret (`openssl rand -hex 64`)
- `VAPID_PRIVATE_KEY` - Web push private key (from rails command)
- `VAPID_PUBLIC_KEY` - Web push public key (from rails command)
- `ACTIVE_RECORD_ENCRYPTION_DETERMINISTIC_KEY` - DB encryption (from rails command)
- `ACTIVE_RECORD_ENCRYPTION_KEY_DERIVATION_SALT` - DB encryption (from rails command)
- `ACTIVE_RECORD_ENCRYPTION_PRIMARY_KEY` - DB encryption (from rails command)

**Service credentials:**
- `SMTP_PASSWORD` - Resend API key
- `AWS_ACCESS_KEY_ID` - Tigris access key
- `AWS_SECRET_ACCESS_KEY` - Tigris secret key
