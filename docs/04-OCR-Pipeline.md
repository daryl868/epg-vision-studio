# OCR Pipeline

## Overview

The OCR pipeline transforms a live video stream into structured XMLTV program data.

The pipeline is deterministic, modular, and testable. Each stage has a single responsibility and may be tested independently.

---

## Pipeline Flow

```text
Provider
    ↓
Channel
    ↓
Background Job
    ↓
FFmpeg Frame Capture
    ↓
Image Crop
    ↓
Image Preprocessing
    ↓
Tesseract OCR
    ↓
Title Cleanup
    ↓
TMDB Matching
    ↓
Program Record
    ↓
XMLTV Generation
```

---

## Stage 1 — Channel Selection

A scan may begin from:

- Single channel
- Entire provider
- Batch provider scan
- Scheduled scan

The worker receives:

- provider_id
- channel_id
- ocr_profile_id

---

## Stage 2 — Frame Capture

FFmpeg captures one or more still images.

Output:

```
data/frames/provider_slug/channel_slug/
```

Future options:

- Multiple frames
- Interval capture
- Motion detection
- Scene change detection

---

## Stage 3 — Crop

The OCR profile defines the crop rectangle.

Crop values:

- x
- y
- width
- height

Output:

```
data/crops/provider_slug/channel_slug/
```

---

## Stage 4 — Image Preprocessing

Possible preprocessing steps:

- grayscale
- resize
- sharpen
- threshold
- denoise
- contrast adjustment

The preprocessing pipeline should be configurable per OCR profile.

---

## Stage 5 — OCR

Tesseract extracts raw text.

Configurable settings:

- language
- psm
- oem
- whitelist

Raw OCR output is stored for troubleshooting.

---

## Stage 6 — Title Cleanup

Cleanup removes noise such as:

- HD
- UHD
- FHD
- Channel names
- Time overlays
- Duplicate years
- Parentheses noise
- OCR artifacts

Output:

```
clean_title
```

---

## Stage 7 — Validation

The cleaned title is scored.

Possible outcomes:

- Valid
- Low confidence
- Unknown

Low-confidence titles may be flagged for review.

---

## Stage 8 — TMDB Matching

The clean title is searched against TMDB.

Store:

- tmdb_id
- media_type
- poster
- backdrop
- overview

Use a local cache before calling TMDB.

---

## Stage 9 — Program Record

Create a normalized program record.

Fields include:

- title
- subtitle
- description
- start
- end
- confidence
- source

---

## Stage 10 — XMLTV Export

Generate XMLTV output using stored program records.

Validation:

- XML schema
- Escaped characters
- Missing fields
- Duplicate entries

---

## Design Principles

- Every stage is replaceable.
- OCR profiles define behavior, not the core pipeline.
- Failures should never crash the worker.
- Every stage produces structured logs.
