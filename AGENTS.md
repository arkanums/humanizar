# Guide for agents

This file explains how to change Humanizar without breaking its package or prompt.

## What this repo contains

Humanizar is an agent skill written in Markdown. `SKILL.md` is the prompt that agents read. The repo has no build step.

Keep the skill portable. Do not write instructions that limit it to one or two agent tools.

## Key files

- `SKILL.md` is the source of truth and the repo's only skill file. It contains portable YAML metadata, an account of why AI text sounds the way it does, and numbered patterns grouped in six sections and ordered by strength and frequency.
- `references/pt-pt.md` holds the rules for European Portuguese: Brazilian forms to correct, punctuation that differs from English, and the Portuguese word lists. `SKILL.md` tells agents to read it for Portuguese text and to write European Portuguese unless the user asks for Brazilian Portuguese. It is written in Portuguese.
- `references/registos.md` holds one section per register (conversational, essay, philosophical, scientific and academic, popular science, narrative). Each says which patterns change in that register. It is written in Portuguese.
- `references/memoria.md` says how the skill offers to save writing rules in a project's memory: the questions it asks the author first, and the points the saved rules must keep.
- `README.md` explains installation, use, and patterns.
- `CHANGELOG.md` holds the release notes, newest first. Old notes keep the pattern numbers their release used.
- `.claude-plugin/plugin.json` describes the Claude plugin and points its skill loader at the root `SKILL.md`.
- `.claude-plugin/marketplace.json` lets users add this repo as a Claude marketplace.
- `.cursor-plugin/plugin.json` describes the Cursor plugin. Omit a `skills` path so Cursor loads the root `SKILL.md`.
- `agents/openai.yaml` holds the display name, short description, and default prompt for OpenAI-compatible agents.
- `scripts/validate-package.py` checks package files and shared values.
- `voz.md` or `voice.md`, when a user saves one next to `SKILL.md`, holds that user's writing sample. `.gitignore` keeps it out of the repo; never commit one.
- `evals/cases.json` holds test cases; `scripts/check-eval.py` checks a rewrite against one case.

## Rules for changes

This repo is `arkanums/humanizar`, an independent version of `blader/humanizer`. Keep the original copyright line in `LICENSE` and the credit in `README.md`.

Keep `SKILL.md` and `README.md` in sync.

- **Patterns:** Patterns are numbered from 1 without gaps, strongest and most frequent first. A new tell earns a pattern only when no existing pattern already implies it; prefer folding it into an existing pattern. If you add, remove, or renumber a pattern, update the README tables, the README section title, and every §reference. The validator derives the count from the headings and checks that README pattern names match them.
- **Version:** Keep the same version in `SKILL.md` under `metadata.version`, the first `CHANGELOG.md` heading, `.claude-plugin/plugin.json`, and `.cursor-plugin/plugin.json`. Do not add a top-level `version` field to the skill.
- **Compatibility:** Keep install and use instructions neutral across agents. Names such as Claude Code, Cursor, OpenCode, and Codex are examples, not limits.
- **Description:** The plugin manifests use the first sentence of the `SKILL.md` description.
- **Length:** Every word of `SKILL.md` is read on each use. The validator caps it at 5,500 words; a change that adds words should earn them.
- **Portuguese:** Put Portuguese word lists and examples in `references/pt-pt.md`, not in `SKILL.md`. Write that file in European Portuguese under the 1990 spelling agreement.
- **Tests:** When a change fixes a rewrite problem, add a case to `evals/cases.json` that shows it.
- **History:** Add a short `CHANGELOG.md` note for any behavior change or non-obvious fix.
- **Checks:** Before publishing, run `python3 scripts/validate-package.py`, `npx skills add . --list`, and `claude plugin validate .`.

## Writing style

Use Plain Language in code comments, prompts, documentation, descriptions, validation messages, and progress reports.

- Lead with the main point.
- Use common words and active voice.
- Keep sentences and paragraphs short.
- Use one term for the same item.
- Use `must` for requirements.
- Use headings, lists, and tables when they help the reader.
- Remove repeated or unnecessary words.
- Limit acronyms and explain technical terms.
- Avoid double negatives.
- Keep exact identifiers, commands, paths, schema fields, quotations, watched phrases, and behavior-bearing examples.
- Keep the full technical meaning.

## Editing the skill

- Keep the YAML metadata valid.
- Treat the prompt below the metadata as the product.
- Prefer a short, clear instruction over another exception or repeated explanation.
