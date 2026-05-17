# Source Reflect

Source Reflect is a Codex skill for analyzing an existing source directory and generating evidence-grounded specs, design documents, module maps, and LLM-readable context packs.

## Install

Install this skill from the repository path:

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo leoriczhao/source-reflect \
  --path source-reflect
```

Restart or refresh the Codex session after installation so the skill is loaded.

## What It Produces

- Human-readable specs and design docs for maintainers and onboarding.
- LLM-readable context packs for future implementation tasks.
- Scale-aware document splits for small projects, medium projects, large repositories, and monorepos.
- Language and project-type-specific analysis focus.

The skill itself lives in [`source-reflect/`](source-reflect/).
