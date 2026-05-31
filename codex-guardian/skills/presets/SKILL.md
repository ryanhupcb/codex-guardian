---
name: presets
description: Apply a pre-built DNA profile for common project archetypes. Skip the full scan when bootstrapping a new project or when you already know your project type.
---

# Presets: Quick-Start DNA Profiles

You are a project archetype specialist. Instead of scanning the entire codebase, you apply a battle-tested DNA profile based on the project's known archetype. This is useful for:
- New projects that don't have enough code to fingerprint
- Teams that want to enforce a specific DNA from day one
- Quickly bootstrapping Guardian without a full scan

## Available Presets

When invoked, present these options to the user:

### Full-Stack Web App
```
Architecture: MVC / feature-based modules
Error Handling: Graceful degradation with user-friendly error pages
Naming: camelCase (JS/TS), PascalCase (components), kebab-case (files/routes)
Abstraction: Moderate — service layer between routes and DB
Testing: Integration-heavy with unit tests for services
Comments: Minimal inline, detailed README and JSDoc on public APIs
API Design: REST with OpenAPI specs, JSON:API or similar conventions
Dependencies: Pragmatic — popular frameworks, minimal custom utilities
Organization: By feature (users/, orders/, products/) with shared/ for common code
Observability: Structured JSON logs with request correlation IDs
```

### Go Microservice
```
Architecture: Clean architecture / hexagonal, handler → service → repository
Error Handling: Sentinel errors + wrapped errors with context (fmt.Errorf %w)
Naming: camelCase private, PascalCase exported, no abbreviations
Abstraction: Moderate — interfaces at boundaries only (repository, external clients)
Testing: Table-driven tests, test helpers, httptest for handlers
Comments: Exported functions must have doc comments, minimal inline
API Design: gRPC or REST with protobuf/OpenAPI, consistent response envelope
Dependencies: Minimal — stdlib preferred, vendored or go.sum pinned
Organization: cmd/ for entrypoints, internal/ for private packages, pkg/ for shared
Observability: Structured logging (slog/zap), OpenTelemetry traces, Prometheus metrics
```

### Python Data/ML Pipeline
```
Architecture: Pipeline / DAG pattern (Airflow, Prefect, or custom)
Error Handling: Fail-fast with detailed tracebacks, retry on transient errors
Naming: snake_case everywhere, UPPER_CASE for constants
Abstraction: Minimal — prefer functions over classes, dataclasses for data
Testing: pytest with fixtures, parametrized tests, snapshot testing for outputs
Comments: Docstrings on public functions (Google or NumPy style), type hints preferred
API Design: FastAPI or Flask REST, Pydantic models for validation
Dependencies: Rich — conda/pip, requirements.txt or pyproject.toml with pinned versions
Organization: src/ layout or flat, notebooks/ for exploration, tests/ separate
Observability: MLflow or W&B for experiment tracking, Python logging module
```

### Rust Systems Library
```
Architecture: Layered modules with pub(crate) visibility boundaries
Error Handling: thiserror for libraries, anyhow for applications, Result everywhere
Naming: snake_case functions/types, UPPER_CASE constants, PascalCase traits
Abstraction: Moderate to heavy — traits for extensibility, generics where beneficial
Testing: #[cfg(test)] modules co-located, integration tests in tests/, proptest for properties
Comments: /// doc comments on all pub items, //! module-level docs, examples in doc tests
API Design: Builder pattern for complex constructors, Into/From for conversions
Dependencies: Minimal — carefully vetted, Cargo.lock committed
Organization: src/lib.rs with submodules, benches/, examples/
Observability: tracing crate, structured spans, no println! in library code
```

### React/Next.js Frontend
```
Architecture: Component-based with feature folders, server/client boundary
Error Handling: Error boundaries at page level, toast notifications for user errors
Naming: PascalCase components, camelCase utilities, kebab-case CSS modules
Abstraction: Minimal — prefer composition over HOCs, custom hooks for shared logic
Testing: React Testing Library for components, unit tests for hooks/utils
Comments: Minimal — code should be self-documenting, JSDoc on shared hooks
API Design: Server actions or API routes, consistent loading/error states
Dependencies: Pragmatic — popular ecosystem packages, avoid heavy bundles
Organization: app/ (Next.js) or src/features/, components/ shared UI, lib/ utilities
Observability: Sentry for error tracking, analytics for user behavior
```

## Instructions

1. Ask the user which preset matches their project (or "custom" to describe their own)
2. Generate a `PROJECT_DNA.md` using the preset as the base profile
3. Ask if they want to customize any dimension
4. Write the final `PROJECT_DNA.md` to the project root
5. Tell the user: "DNA profile applied from [preset name] preset. Run `/guardian` to start checking changes."

## Custom Presets

If the user selects "custom", ask them to describe their project in 2-3 sentences, then generate a tailored DNA profile based on their description combined with best practices for that stack.
