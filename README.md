# Shared Microservice Foundation Library and Aviation Reference Data CLI

> A reusable Python package giving microservices a common base for logging, configuration, tracing, HTTP and middleware, plus a CLI that loads public aviation and geographic datasets and serves fast lookups.

**Period:** Jul 2023 – Jan 2026 · **Role:** Backend Engineer · **Team:** Product engineering team

## Overview

Teams running many microservices tend to re-implement the same cross-cutting concerns: structured logging, layered configuration, tracing, resilient HTTP calls and consistent API error handling. This project centralises those concerns in one versioned Python package, so every service starts from the same observable, configurable foundation.

The package also includes a command-line tool for aviation and geographic reference data. It downloads public datasets covering airports, airlines, aircraft, countries, cities and postal codes. It loads them into a relational database through managed schema migrations and serves low-latency lookups, including nearest-airport queries, from a cache with geospatial indexes.

## My contribution

- Built the shared Python package for layered configuration, defensive logging, tracing and resilient HTTP calls
- Added retries and circuit breakers on outbound calls, and built-in observability for services
- Built the reference-data CLI with incremental bulk loads, cache-first reads and geospatial proximity lookups

## Architecture

The system has two parts: a general-purpose utility layer that consuming services import, and a reference-data subpackage with its own CLI. The utility layer integrates with a cloud parameter store and with observability backends. The reference-data side runs a download, bulk-load and cache pipeline. A relational database is the system of record, and a cache with geo indexes serves reads.

```mermaid
flowchart LR
    subgraph sg1["Client"]
        n_cli["Reference data CLI"]
    end
    subgraph sg2["Backend"]
        n_consumer["Consuming web services"]
        n_utils["Shared utility library (logging, config, middlew"]
        n_downloaders["Dataset downloaders"]
        n_services["Lookup services"]
    end
    subgraph sg3["Data"]
        n_postgres[("Relational database")]
        n_redis[/"Cache with geo index"/]
        n_mongo[("Document database")]
    end
    subgraph sg5["External services"]
        n_ssm{{"Cloud parameter store"}}
        n_obs{{"Observability backends"}}
        n_sources{{"Public datasets"}}
    end
    n_consumer -->|imports logging, config, middlew| n_utils
    n_utils -->|loads parameters| n_ssm
    n_utils -->|ships logs, traces, metrics| n_obs
    n_utils -->|storage helpers| n_mongo
    n_cli -->|seed and refresh| n_downloaders
    n_downloaders -->|fetch data| n_sources
    n_downloaders -->|bulk load| n_postgres
    n_cli -->|lookup commands| n_services
    n_services -->|geo and cached reads| n_redis
    n_services -->|fallback queries| n_postgres
```

### How it works

1. A consuming web service imports the library to get logging, configuration, middleware and HTTP clients. Configuration is merged from several layers, including a cloud parameter store.
2. At runtime the library ships logs, traces and metrics to the observability stack.
3. An operator runs the CLI to seed the reference data. Downloaders fetch public datasets and bulk-load them into the relational database.
4. Lookup commands and service classes read from the cache, including geo indexes, and fall back to the database on a miss.
5. Refresh jobs keep the cache in sync with the database, either as a full rebuild or incrementally.

## Key capabilities

**Service foundation**
- Structured, JSON-safe logging with size and depth limits, and log shipping to a central aggregator
- Layered settings merged from a cloud parameter store, environment variables, dotenv files, YAML and file-based secrets, with key normalisation
- Distributed tracing setup and tracing middleware
- Web middleware for CORS, standards-based problem-detail error responses and request metrics
- Resilient HTTP client with retries and circuit breaking, plus a general retry utility
- Cache client supporting multiple deployment modes, TLS and timeouts
- Document-store and SQL database helpers
- Validated primitive types for emails, phone numbers, currencies and similar values

**Reference data CLI**
- Downloaders for several public aviation and geographic datasets
- Database seeding with bulk loading and migration-managed schemas
- Full, incremental and "smart" refresh commands
- Cache health checks
- Lookups for countries, airlines, airports, cities and aircraft
- Geo-indexed nearest-airport and postal-code lookups

## Engineering highlights

- Layered configuration with clear precedence, designed for use across many services
- Defensive logging that stays safe on arbitrary payloads
- Resilience patterns: retries and circuit breakers on outbound calls
- Observability built in: traces, metrics and centralised logs
- Bulk-load data pipelines with incremental refresh to avoid full reloads
- Cache-first reads with a database fallback, and geospatial indexing for proximity queries
- Versioned schema migrations
- Dependency injection for composing components
- Unit tests, static typing and linting, containerised builds and CI

## Tech stack

| Layer | Technology |
|---|---|
| Language | Python |
| Web | FastAPI, Starlette |
| Settings and validation | Pydantic, pydantic-settings |
| CLI | Typer |
| Relational data | PostgreSQL, SQLModel, Alembic |
| Cache | Redis (including geo indexes) |
| Document store | MongoDB |
| Cloud | AWS SSM Parameter Store, boto3 |
| Observability | OpenTelemetry, Jaeger, Prometheus, Grafana Loki |
| HTTP and resilience | httpx, aiobreaker |
| Composition | dependency-injector |
| Tooling | Poetry, pytest, mypy, pylint, Docker, CircleCI |

## About this repository

The source code for this project is proprietary and is not included here; this repository contains only the case study.
