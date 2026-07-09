# Worker System

## Overview

All long-running work executes outside the Flask request cycle.

The web application submits jobs to the queue.

Workers perform processing independently.

---

## Initial Stack

- Redis
- RQ
- Flask Application Context
- SQLAlchemy

---

## Job Types

- scan_provider
- scan_channel
- batch_scan
- capture_frame
- run_ocr
- generate_xmltv
- provider_health_check
- tmdb_lookup

---

## Job Lifecycle

```text
Queued
    ↓
Running
    ↓
Completed
```

Failures:

```text
Running
    ↓
Failed
    ↓
Retry (optional)
```

---

## Job Status

Every job stores:

- status
- progress
- message
- started_at
- completed_at
- failed_at
- duration

---

## Progress Updates

Initial implementation:

HTTP polling every few seconds.

Future options:

- Server-Sent Events
- WebSockets

---

## Retry Policy

Retry:

- temporary network failures
- FFmpeg timeout
- TMDB timeout

Do not retry:

- invalid provider
- invalid OCR profile
- malformed configuration

---

## Logging

Each job logs:

- job_id
- provider
- channel
- stage
- duration
- status
- error

---

## Cancellation

Users may cancel queued or running jobs.

Workers should stop gracefully.

---

## Worker Rules

- No direct UI interaction.
- No Flask route logic.
- Call services only.
- Update progress frequently.
- Always clean up temporary files.
