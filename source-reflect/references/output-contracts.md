# Output Contracts

Use these contracts to choose documentation shape, split strategy, and evidence style.

## Target Selection

If the user does not specify a target, produce both human-readable and LLM-readable outputs.

- Human-readable: optimized for maintainers, reviewers, onboarding, and architectural discussion.
- LLM-readable: optimized for future agents, deterministic retrieval, planning, and implementation handoff.
- Both: keep separate files. Do not flatten them into a single doc unless the project is tiny or the user asks for one file.

## Default Output Location

Default to `docs/source-reflect/` unless the repository already uses a clear docs convention such as `docs/architecture/`, `adr/`, `specs/`, or package-local docs.

Common file set:

- `README.md`: index, scope, generated date, project coverage, and how to read the docs.
- `SPEC.md`: current behavior and externally visible contracts.
- `DESIGN.md`: architecture, module boundaries, core flows, rationale, and tradeoffs.
- `LLM_CONTEXT.md`: compact structured context for future LLM work.
- `modules/<name>.md`: per-module docs for medium and large projects.
- `flows/<name>.md`: sequence-level docs for important workflows.
- `interfaces/<name>.md`: API, event, schema, CLI, plugin, or file format contracts.
- `coverage.md`: what was inspected, what was skipped, confidence, and open questions.

## Scale-Based Splitting

Use file count, source LOC, number of packages/services, and conceptual boundaries as signals. Do not rely on one metric only.

Small project:

- Rough guide: fewer than 50 source files, fewer than 10k source LOC, or one main runtime.
- Produce `SPEC.md`, `DESIGN.md`, and optionally `LLM_CONTEXT.md`.
- Keep module details inside the main docs.

Medium project:

- Rough guide: 50-300 source files, 10k-80k source LOC, multiple modules, or several workflows.
- Produce an index plus module and flow docs.
- Split by user-visible workflow first, then by module when workflows cross many files.

Large project or monorepo:

- Rough guide: more than 300 source files, more than 80k source LOC, multiple packages/services/apps, or mixed languages.
- Start with an inventory and coverage map.
- Produce package/service docs, interface contracts, dependency maps, and a phased documentation backlog.
- For partial analysis, clearly mark covered and uncovered areas. Avoid pretending the whole repository was fully inspected.

## Human-Readable Contract

Use clear prose, but keep claims traceable to files.

Recommended structure:

1. Purpose and scope
2. Product or system behavior
3. Architecture overview
4. Main workflows
5. Module breakdown
6. Public interfaces and contracts
7. Data model and state
8. Runtime, build, configuration, and deployment
9. Testing and quality signals
10. Risks, constraints, and known unknowns
11. Change guide for future work

Prefer diagrams when they clarify a real boundary or flow. Mermaid is fine for architecture, dependency, and sequence diagrams.

## LLM-Readable Contract

Use stable headings and dense bullets. Include enough file evidence for another agent to resume without rediscovering everything.

Recommended structure:

```markdown
# LLM Context

## Scope
- root:
- included:
- excluded:
- generated_at:

## Repository Type
- languages:
- frameworks:
- package_manager:
- runtimes:
- build_system:
- test_system:

## Source Evidence
- path:
  role:
  important_symbols:
  notes:

## Architecture Facts
- id:
  claim:
  evidence:
  confidence: high|medium|low

## Interfaces
- name:
  kind: api|event|cli|schema|file-format|module|plugin
  provider:
  consumers:
  contract:
  evidence:

## Invariants
- invariant:
  why_it_matters:
  evidence:

## Workflows
- name:
  trigger:
  path:
  side_effects:
  failure_modes:
  evidence:

## Task Slices
- id:
  area:
  likely_files:
  dependencies:
  risks:

## Unknowns
- question:
  why_it_matters:
  suggested_check:
```

## Evidence Style

- Include paths for central claims.
- Include line numbers when practical and stable enough to be useful.
- Separate direct evidence from inference. Phrases such as "inferred from route registration" are acceptable.
- Prefer source files over generated, vendored, build, or lock files unless those files define the actual contract.
- Capture command evidence when commands were run, including whether they passed, failed, or were skipped.

## Quality Bar

Before finalizing, check:

- Important paths exist.
- Entry points and build/test commands are accurate.
- Module names match the repository.
- Proposed splits mirror real boundaries.
- Unknowns are visible.
- Human-readable docs can onboard a maintainer.
- LLM-readable docs can guide a future implementation task without restating the whole repository.
