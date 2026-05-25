# Project Focus

Load this after classifying the repository. Use it to bias analysis toward what matters for the detected language, framework, and project type.

## Selection Rules

Read selectively:

- Always use `Universal Focus`.
- Add only the matched project-type or language sections.
- For mixed projects, choose the top 2-3 relevant sections by entrypoint count, deployable units, or user request.
- If the project type is unclear, inspect manifests and entrypoints first, then return to this file for the closest match.
- Do not load every section just because the repository is multi-language.

## Universal Focus

Always capture:

- Entry points and public surfaces.
- Module boundaries and dependency direction.
- Data and state ownership.
- Build, test, run, and deploy paths.
- External dependencies and integration contracts.
- Error handling, logging, configuration, and security-sensitive flows.
- Generated files, vendored code, and artifacts that should be excluded or treated cautiously.

## Web Frontend

Emphasize routes, page structure, component hierarchy, state management, API clients, design system, forms, validation, accessibility, styling strategy, bundler, environment variables, and test coverage.

Useful evidence: `package.json`, router config, app entrypoint, component directories, API client modules, state stores, CSS/theme files, end-to-end tests.

## Backend Service

Emphasize route registration, controllers/handlers, services, middleware, auth, authorization, persistence, migrations, background jobs, queues, caching, configuration, observability, and deployment.

Useful evidence: server entrypoint, route files, dependency injection setup, schema/migration files, ORM models, worker definitions, Docker/Kubernetes/infra files, integration tests.

## CLI or Developer Tool

Emphasize commands, flags, config discovery, filesystem effects, subprocess calls, plugin points, error messages, logging, idempotency, and packaging.

Useful evidence: command registration, parser setup, help text tests, install scripts, package metadata, fixtures.

## Library or SDK

Emphasize public API, compatibility guarantees, versioning, examples, types, extension points, error model, dependency surface, and backward-compatibility risks.

Useful evidence: exports, generated docs, examples, tests, changelog, package metadata, type declarations.

## Monorepo

Emphasize workspace graph, package ownership, shared libraries, app/service boundaries, cross-package dependencies, build orchestration, cache behavior, release flow, and affected-test strategy.

Useful evidence: workspace manifests, build tool config, package graph files, root scripts, CI config, shared package imports.

## Python

Emphasize package layout, import boundaries, CLI entrypoints, dependency groups, virtual environment assumptions, typing, notebooks, data files, serialization formats, and test fixtures.

Useful evidence: `pyproject.toml`, `setup.py`, `requirements*.txt`, package `__init__.py`, CLI modules, tests, notebooks, data pipeline configs.

## JavaScript or TypeScript

Emphasize runtime target, package manager, module format, build scripts, framework conventions, type boundaries, generated clients, lint/test setup, and environment variables.

Useful evidence: `package.json`, lockfile type, `tsconfig*.json`, bundler config, framework config, source entrypoints, test config.

## Go

Emphasize packages, interfaces, command roots, context propagation, concurrency, error handling, module boundaries, generated code, and integration tests.

Useful evidence: `go.mod`, `cmd/`, `internal/`, interface definitions, goroutine/channel use, build tags, generated files.

## Rust

Emphasize crates, features, traits, ownership boundaries, async runtime, unsafe code, error types, serialization, and binary/library split.

Useful evidence: `Cargo.toml`, workspace config, `src/lib.rs`, `src/main.rs`, feature flags, trait impls, tests, benches.

## Java or Kotlin

Emphasize module layout, Gradle/Maven config, framework conventions, dependency injection, layers, data access, transactions, async processing, and packaging.

Useful evidence: `build.gradle*`, `pom.xml`, application entrypoint, controller/service/repository packages, config classes, tests.

## C or C++

Emphasize build system, target platforms, ownership/lifetime conventions, ABI/API surfaces, threading, memory management, compile flags, generated code, and external libraries.

Useful evidence: `CMakeLists.txt`, Makefiles, headers, public include dirs, platform conditionals, ownership comments, tests, sanitizers.

## Swift or Mobile App

Emphasize app lifecycle, navigation, views, state, async behavior, persistence, permissions, networking, build schemes, and platform-specific constraints.

Useful evidence: project files, app entrypoint, view models, persistence layer, networking layer, entitlement/config files, UI tests.

## Data, ML, or Analytics

Emphasize data sources, schemas, transformations, training/inference flow, evaluation, reproducibility, config, lineage, privacy, and runtime environments.

Useful evidence: pipeline DAGs, notebooks, model configs, dataset schemas, feature code, training scripts, evaluation reports, deployment code.

## Infrastructure or DevOps

Emphasize environments, state backends, network boundaries, secrets, IAM, deployment order, rollback, drift detection, and operational runbooks.

Useful evidence: Terraform, Pulumi, Kubernetes, Docker, Helm, CI/CD config, environment overlays, policy files.

## HDL, EDA, or Embedded

Emphasize top modules, generated artifacts, constraints, simulation flow, synthesis/build toolchain, board/device targets, timing assumptions, register maps, and hardware/software boundaries.

Useful evidence: HDL top files, project manifests, constraints, generated source rules, simulation scripts, board config, firmware entrypoints.
