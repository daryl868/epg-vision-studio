# EPG Vision Studio System Design Specification

## Vision

EPG Vision Studio is a professional OCR-based XMLTV/EPG generation platform built as a clean, commercial-quality Flask application.

## Goals

- Provider management
- Channel scanning
- FFmpeg frame capture
- OCR Studio with crop editor
- Tesseract OCR extraction
- Plugin-based OCR profiles
- Automatic title cleanup
- TMDB metadata enrichment
- XMLTV generation
- Background job processing
- Live progress updates
- Provider self-healing
- Professional logging
- SQLite initially, PostgreSQL-ready later
- Docker-ready deployment
- Unit-testable modular architecture

## Non-Goals

- No prototype shortcuts
- No hardcoded provider fixes in core logic
- No business logic inside routes
- No long-running work inside web requests
- No production code before architecture approval

## High-Level Flow

Provider import  
→ Channel discovery  
→ Background scan job  
→ FFmpeg frame capture  
→ Crop/preprocess image  
→ Tesseract OCR  
→ Title cleanup  
→ TMDB match  
→ Program record  
→ XMLTV export

## System Layers

- Web UI
- REST API
- Service layer
- Repository layer
- SQLAlchemy models
- Background workers
- OCR profile plugins
- External integrations

## Definition of Done

Milestone 0 is complete when the architecture, database design, API design, OCR pipeline, worker design, provider format, UI direction, and roadmap are documented and approved.

# EPG Vision Studio System Design Specification

## Vision

EPG Vision Studio is a professional OCR-based XMLTV/EPG generation platform built as a clean, commercial-quality Flask application.

## Goals

- Provider management
- Channel scanning
- FFmpeg frame capture
- OCR Studio with crop editor
- Tesseract OCR extraction
- Plugin-based OCR profiles
- Automatic title cleanup
- TMDB metadata enrichment
- XMLTV generation
- Background job processing
- Live progress updates
- Provider self-healing
- Professional logging
- SQLite initially, PostgreSQL-ready later
- Docker-ready deployment
- Unit-testable modular architecture

## Non-Goals

- No prototype shortcuts
- No hardcoded provider fixes in core logic
- No business logic inside routes
- No long-running work inside web requests
- No production code before architecture approval

## High-Level Flow

Provider import → Channel discovery → Background scan job → FFmpeg frame capture → Crop/preprocess image → Tesseract OCR → Title cleanup → TMDB match → Program record → XMLTV export

## System Layers

- Web UI
- REST API
- Service layer
- Repository layer
- SQLAlchemy models
- Background workers
- OCR profile plugins
- External integrations

## Definition of Done

Milestone 0 is complete when the architecture, database design, API design, OCR pipeline, worker design, provider format, UI direction, and roadmap are documented and approved.
