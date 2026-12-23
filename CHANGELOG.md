# Changelog

## Unreleased

- `mad-skills init` now exits with a clear error instead of a traceback when a
  prompt hits end of input; the GitHub prompts that run after files are written
  skip their step on end of input.
- Add opt-in `setup-nightly` and `nightly-implement` skills for per-project Codex
  schedules, scoped standing authorization, prerequisite checks without a trial
  run, and bounded medium-effort fixes with fresh high-effort reviews.
- Add the read-only `nightly-candidate` command for open-PR skipping and paginated
  oldest-actionable issue selection using project label mappings.

- Add the `preview-django-page` skill and its development-only, memory-backed
  Django template rendering helper.
- Bootstrap the `mad-skills` profiles, configuration, CLI, checks, shared skills,
  documentation, and Codex/Claude installation workflow.
