# Agent Instructions

## Agent Skills

- [APM](https://github.com/microsoft/apm) deploys the pinned Skills from
  `apm.yml` and `apm.lock.yaml` to `.agents/skills/`. Do not edit the
  generated directory. Change Skill sources in [aoirint/skills](https://github.com/aoirint/skills).
- Keep this unpublished APM project at `version: 0.0.0` until its distribution
  and versioning design is explicitly decided.
- Use `.agents/skills/apm-workflow/` for changes. Review the source, pin,
  license, and cooldown; preserve owned outputs before rebuilding the ledger.
  Commit the manifest, lockfile, notices, and generated files together.
- If a maintainer waives the seven-day wait for a direct `aoirint/skills`
  commit, record the exact SHA and exception once under
  [Third-Party Notices](THIRD_PARTY_NOTICES.md#aoirintskills).
  Review and enforce cooldown for its dependencies independently.

## Project rules

- Keep `RemoteVoiceSplit/Plugin.cs` limited to logger setup and integration
  lifecycle wiring. Keep base-game assemblies out of build dependencies.
- See [source layout](docs/architecture/source-layout.md) for ownership and
  [development operations](docs/operations/development.md) for restore, lint,
  tests, and local prerelease builds.
- Use `.agents/skills/domain-architecture-docs-workflow/` for documentation
  structure and `.agents/skills/prose-quality-check/` for wording.
- Squash merges use `<pull request title> (#<number>)`.
