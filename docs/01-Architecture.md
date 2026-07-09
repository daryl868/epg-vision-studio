# Architecture

## Architecture Style

EPG Vision Studio uses a layered modular architecture.

## Layers

### Web Layer

Renders browser pages and handles UI interactions.

### API Layer

Provides JSON endpoints for frontend and automation.

### Service Layer

Contains business logic.

Examples:

- ProviderService
- ChannelService
- OCRService
- XMLTVService
- TMDBService
- JobService
- HealthService

### Repository Layer

Handles database access only.

### Model Layer

Defines SQLAlchemy models.

### Worker Layer

Runs long-running jobs outside the Flask request cycle.

### OCR Profile Layer

Defines provider-specific OCR behavior through plugins and profiles.

## Core Rule

Routes do not perform business logic.

Routes call services. Services call repositories. Workers call services. Repositories talk to the database.

## Planned Application Structure

app/
api/
web/
models/
repositories/
services/
workers/
ocr_profiles/
templates/
static/
config.py
extensions.py
logging_config.py

## Domain Events

The platform should support lightweight domain events such as:

- ProviderImported
- ChannelDiscovered
- FrameCaptured
- OCRCompleted
- TitleCleaned
- TMDBMatched
- ProgramCreated
- XMLTVGenerated
- ProviderHealthChanged
