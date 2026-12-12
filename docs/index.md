---
title: Overview & Benchmarks
order: 1
---
# Zero-Dependency Node.js Infrastructure Suite

Welcome to the official documentation for the **Momentum Labs Zero-Dependency Node.js Suite** by **Collokim (`@gologerke-lgtm`)**. Every tool is engineered purely on native Node.js APIs (`node:http`, `node:crypto`, `node:sqlite`, `node:fs`, `node:net`) with zero external `npm` dependencies.

## Verified Throughput Benchmarks
- **NanoGate (`v1.0.0`):** `2,428,917 ops/sec` token-bucket rate limiter · `86,278 ops/sec` HMAC-SHA256 webhook verifier
- **NanoKV (`v1.0.0`):** `365,581 GET ops/sec` · `135,148 SET ops/sec` persistent AOF + TTL engine
- **NanoDocs (`v1.0.0`):** `92,967 pages/sec` Markdown-to-HTML compiler
- **NanoQueue (`v1.0.1`):** `14,884 jobs/sec` binary-search priority queue with dead-letter routing

> Get pre-built release archives and commercial licenses on Whop: **Momentum Labs (`whop.com`)**
