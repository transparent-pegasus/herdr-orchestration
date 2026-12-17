# v0.10.0 — Opt-in same-agent subagents

The base is herdr-orchestration `eb46b18` (v0.9.3). The source is
herdrpowers `main` at `046e83e` (v1.31.0).

## Sync boundary

The [2026-12-13 sync](2026-12-13-orchestration-sync.md) reviewed through
`864c056`. This sync reviews `864c056..046e83e` across orchestration
skills, profiles, and associated tests.

## Imported

| Item | Source | Result |
| --- | --- | --- |
| Same-agent subagent routing | `7258ccc` | When enabled, each valid concrete `delegate` slot matching the effective owner's agent kind first uses a fresh native subagent. Verify model and effort through the runtime. If it cannot honor a pin, use the verified pane route for that target. |
| Configuration and checks | `7258ccc` | Add the independent strict boolean `subagent_same_agent`, default false. Profiles inherit omitted settings and can explicitly override them. The profile tests cover defaults, precedence, and routing guidance. |

## Excluded

| Item | Reason |
| --- | --- |
| Superpowers v7.1.0 refresh and herdrpowers workflow changes | Pack workflows, execution strategies, and changelogs are outside standalone orchestration. |

## Beyond upstream

Standalone routing uses `.herdr-orchestration/`, the profiles within
`skills/orchestration/profiles/`, and the standalone plan and integration
review gates. Integration review counts independently working subagents
and panes. The worker-pane scripts and lifecycle environment variables
retain their standalone interface.

## Validation

- `npm ci` completed. The audit reported 22 findings in existing locked
  dependencies (17 moderate, 2 high, and 3 critical).
- `npm test` passed all 141 tests. The pane-model, effort, Muse, and skill-size
  shell checks passed.
- Python passed 16 composer and probe tests and 4 Herdr guide tests.
- Both Claude validators and the Antigravity validator passed.
- All declared release versions are `0.10.0`.
- A fresh reviewer checked the diff and the resulting clarification of
  worker-based integration review. The offline checks do not start a
  live model-pinned subagent.
