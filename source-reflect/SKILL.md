---
name: source-reflect
description: Analyze an existing source directory or repository and turn code evidence into specs, architecture/design docs, module maps, and LLM-readable context packs. Use when Codex is asked to inspect the current directory/codebase, reverse-engineer implementation behavior, document system design, generate human-readable or LLM-readable specs, split documentation by project size, or adapt analysis focus to a project's language, framework, or domain.
---

# Source Reflect

## Overview

Use this skill to inspect a codebase from the files on disk and produce evidence-grounded specifications and design documentation. Prefer current repository facts over assumptions, and separate "what exists" from "what should be changed."

## Core Rules

- Inspect the actual directory before writing docs. Start with manifests, build files, docs, tests, entrypoints, and the file tree.
- Treat generated docs as code-derived artifacts. Cite important files, symbols, routes, schemas, or commands when claims depend on them.
- Ask only for decisions that cannot be inferred safely, such as where to write output or whether the target is human-readable, LLM-readable, or both.
- State uncertainty explicitly. Use "unknown", "not found", or "inferred from..." instead of inventing missing requirements.
- Distinguish current-state specs from proposed design changes. If the user asks for design docs for the current system, document the implemented design first.
- Do not claim tests, builds, migrations, or runtime behavior were verified unless commands were actually run.

## Workflow

1. Define scope and target.
   - Scope defaults to the current working directory.
   - Output target defaults to both human-readable and LLM-readable when the user does not specify.
   - If writing files, default to `docs/source-reflect/` unless the repository has a stronger existing docs convention.

2. Inventory the repository.
   - Use fast file discovery first, such as `rg --files`, then inspect the top-level layout.
   - Identify language, framework, package manager, build system, test system, runtime entrypoints, configuration, documentation, and generated/vendor directories to ignore.
   - Read only the relevant sections of `references/project-focus.md` after classifying the project. Use the universal section plus the matched language or project-type sections, not the whole file by default.

3. Build the system map.
   - Trace public entrypoints inward: UI routes, API routes, CLI commands, services, workers, libraries, build steps, tests, and deployment surfaces.
   - Record modules, ownership boundaries, data models, external dependencies, state stores, protocols, workflows, and invariants.
   - For large repositories or repositories with more than 100 source files, cap the first deep pass at the top 15-20 modules, entrypoints, or workflows. Put the rest in coverage notes and a phased follow-up plan.
   - Prefer source-level evidence over README claims when they conflict.

4. Choose documentation granularity.
   - Small project: one concise spec and one design document are usually enough.
   - Medium project: create an overview plus module or flow documents.
   - Large project or monorepo: create an index, coverage map, package/service docs, interface contracts, and a phased plan for uncovered areas.
   - When scale signals conflict, prefer real architecture boundaries and entrypoint count first, source-file count second, and LOC only as a depth signal.
   - Load `references/output-contracts.md` before writing final docs.

5. Write outputs.
   - Human-readable docs should explain purpose, architecture, workflows, tradeoffs, and operational guidance in clear prose.
   - LLM-readable outputs should be dense, structured, stable, and explicit about scope, evidence, contracts, invariants, and unknowns.
   - For both targets, produce a human narrative and a separate LLM context pack rather than compromising both into one format.

6. Validate the docs against the repository.
   - Re-check paths, public APIs, route names, config keys, schema names, and important command names.
   - Mark stale docs or unverified behavior.
   - Include a short "coverage and confidence" section for large or partially inspected repositories.

## Useful Additions

When the user leaves room to extend the request, consider adding:

- A glossary for domain terms, acronyms, and internal names.
- An architecture decision log for major implemented choices and inferred rationales.
- Interface contracts for APIs, events, storage, CLI commands, plugin boundaries, or generated files.
- A change-impact map that shows which modules are risky to edit together.
- A task breakdown for future implementation work, especially for LLM handoff.
- Diagrams only when they clarify structure or flow; keep them source-grounded.
- A "known unknowns" section instead of hiding missing context.

## Reference Files

- `references/output-contracts.md`: Read when choosing output files, headings, LLM-readable structure, evidence style, and scale-based splitting.
- `references/project-focus.md`: Read selectively after identifying languages, frameworks, or project type to adjust analysis emphasis.
