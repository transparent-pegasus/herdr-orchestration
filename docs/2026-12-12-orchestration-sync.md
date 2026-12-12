# v0.9.2 — Gemini 4 Carbon reviewer

The base is herdr-orchestration `805ea83` (v0.9.1). The source is
herdrpowers `main` at `19da776`.

## Sync boundary

The [2026-11-24 sync](2026-11-24-orchestration-sync.md) reviewed through
`0dfb1da`. This sync covers the orchestration skills, profiles, and their
tests in `0dfb1da..19da776`.

## Imported

| Item | Source | Result |
| --- | --- | --- |
| `fable` reviewer | `408d108` | The Antigravity reviewer uses Gemini 4 Carbon at High effort. |
| `neon-fable` reviewer | `19da776` | The Antigravity reviewer uses Gemini 4 Carbon at High effort. The orchestrator uses Gemini 4 Neon at XHigh effort. |

## Excluded

| Item | Reason |
| --- | --- |
| Workflow commands, pack documentation, and changelogs | Outside the standalone orchestration sync boundary. The source commits only change the two profiles. |

## Beyond upstream

Standalone profiles ship inside `skills/orchestration/profiles/`. The
profile README names the new reviewer, and the consumer configuration path
and lifecycle variables retain the standalone names.

## Validation

- Both profile files match the source commit byte for byte.
- `npm ci` completed. The audit reported 21 findings in the existing locked
  dependencies (16 moderate, 2 high, and 3 critical).
- `npm test` passed all 138 tests. The pane-model, effort, Muse, and skill-size
  shell checks passed.
- Python passed 16 composer and probe tests and 4 Herdr guide tests.
- Both Claude validators and the Antigravity validator passed with their
  usual plugin metadata notices.
- The manifests and package files agree on version `0.9.2`.
- A fresh subagent reviewed the profile diff, version bump, and sync record.
  The checks use fixtures and do not run a live Carbon review.
