# v0.9.3 — GPT-6.3-Astra reviewer

The base is herdr-orchestration `fa590f4` (v0.9.2). The source is
herdrpowers `main` at `864c056`.

## Sync boundary

The [2026-12-12 sync](2026-12-12-orchestration-sync.md) reviewed through
`19da776`. This sync covers the orchestration skills, profiles, and their
tests in `19da776..864c056`.

## Imported

| Item | Source | Result |
| --- | --- | --- |
| `fable` Codex reviewer | `1bfa47f` | The reviewer uses GPT-6.3-Astra at max effort. |
| `neon-fable` Codex reviewer | `f466c20` | The reviewer uses GPT-6.3-Astra at max effort. |
| Profile descriptions | `864c056` | The profile table names GPT-6.3-Astra and Gemini 4 Carbon as reviewers. |

## Excluded

| Item | Reason |
| --- | --- |
| Workflow commands, pack documentation, and changelogs | Outside the standalone synchronization boundary. The three source commits change only profiles and their README. |

## Beyond upstream

Standalone profiles ship inside `skills/orchestration/profiles/`. The profile
table retains the Gemini 4 Carbon reviewer’s High effort, and the consumer
configuration path and lifecycle variables retain the standalone names.

## Validation

- Both profile YAML files match the source commit byte for byte.
- `npm ci` completed. The audit reported 21 findings in the existing locked
  dependencies (16 moderate, 2 high, and 3 critical).
- `npm test` passed all 138 tests. The pane-model, effort, Muse, and skill-size
  shell checks passed.
- Python passed 16 composer and probe tests and 4 Herdr guide tests.
- The two Claude validators and the Antigravity validator passed.
- All declared release versions are `0.9.3`.
- A fresh subagent reviewed the diff. The offline checks do not start a live
  GPT-6.3-Astra reviewer.
