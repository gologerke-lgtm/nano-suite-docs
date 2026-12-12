---
title: CLI Infrastructure Tools
order: 2
---
# CLI Infrastructure Tools

## 1. EnvShield (`v1.1.0`)
Audit `.env` files, generate `.env.example` templates, scan for leaked AWS/Stripe/GitHub keys, and install Git pre-commit hooks.

    node bin/envshield.js template .env
    node bin/envshield.js check .env .env.example
    node bin/envshield.js scan .
    node bin/envshield.js hook .

## 2. NanoGate (`v1.0.0`)
Reverse-proxy API gateway with token-bucket rate limiting (`429 Retry-After`), Bearer auth, and HMAC-SHA256 webhook verification.

    node bin/nanogate.js --port 8080 --target-port 3000 --capacity 60 --refill 1

## 3. NanoCron (`v1.0.0`) & NanoLog (`v1.0.0`)
Schedule 5-field cron tasks with exponential-backoff retries (`nanocron`) and tail NDJSON logs with rolling error-spike webhook alerts (`nanolog`).
