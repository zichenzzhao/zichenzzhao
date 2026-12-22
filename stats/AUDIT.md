# Live audit ledger

**Status: WARN** · data as of 2026-12-21 21:53 ET · [run log](https://github.com/zichenzzhao/zichenzzhao/actions/runs/50958010479)

Source: GitHub `zichenzzhao/*` (fresh clone each run). Every number on the profile is recomputed from these exact commits by [`scripts/update_stats.py`](../scripts/update_stats.py). Repos are private; this ledger publishes counts and commit SHAs only.

## Commits audited

| Repo | Commit audited | Committed | All commits | Mine (counted) | Others' (excluded) | Mirror sync (excluded) | Merges (excluded) |
|---|---|---|--:|--:|--:|--:|--:|
| `abcd-engine` | `e55278c` | 2026-10-28 | 10 | 7 | 0 | 3 | 0 |
| `aible_ABCD` | `2f9d647` | 2026-10-26 | 7 | 4 | 0 | 3 | 0 |
| `engineerhub` | `fc27677` | 2026-10-26 | 22 | 19 | 0 | 3 | 0 |
| `MAPLAB_Database` | `18c5305` | 2026-11-12 | 98 | 95 | 0 | 3 | 8 |
| `MAPLAB_MNE` | `917e546` | 2026-12-21 | 153 | 150 | 0 | 3 | 3 |
| `maplab_web` | `6c596d7` | 2026-12-16 | 70 | 67 | 0 | 3 | 0 |
| `redcap-config` | `659b4eb` | 2026-10-26 | 6 | 3 | 0 | 3 | 0 |
| `ReMAP` | `00bae6b` | 2026-10-26 | 8 | 5 | 0 | 3 | 0 |
| `Synthetic_EEG_Cocaine` | `6401570` | 2026-10-26 | 38 | 35 | 0 | 3 | 0 |

## Where every line I added went

Only the first column is shown on the profile. A row reconciles when the buckets add up to the raw total.

| Repo | Raw lines added | Counted as code | Docs / config | Notebooks | Data / binary / lockfiles | Outputs / backups / assets | Generated | Colleague / vendored | Other file types | Reconciles |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|:-:|
| `abcd-engine` | 23,337 | 7,815 | 1,669 | 0 | 378 | 13,019 | 0 | 405 | 51 | ✅ |
| `aible_ABCD` | 89 | 79 | 1 | 0 | 3 | 3 | 0 | 0 | 3 | ✅ |
| `engineerhub` | 27,569 | 13,242 | 1,094 | 0 | 4,026 | 8,824 | 0 | 0 | 383 | ✅ |
| `MAPLAB_Database` | 124,948 | 89,534 | 8,992 | 0 | 6,346 | 17,091 | 1,346 | 0 | 1,639 | ✅ |
| `MAPLAB_MNE` | 8,005,452 | 96,434 | 12,530 | 5,842 | 330,409 | 6,666,607 | 3,628 | 884,834 | 5,168 | ✅ |
| `maplab_web` | 70,759 | 11,522 | 2,117 | 0 | 7,778 | 44,723 | 48 | 0 | 4,571 | ✅ |
| `redcap-config` | 898 | 464 | 409 | 0 | 0 | 0 | 0 | 0 | 25 | ✅ |
| `ReMAP` | 2,305 | 309 | 350 | 0 | 0 | 0 | 0 | 1,410 | 236 | ✅ |
| `Synthetic_EEG_Cocaine` | 1,132,330 | 0 | 546 | 84,555 | 5,002 | 1,039,699 | 0 | 0 | 2,528 | ✅ |

## Flags

- ⚠️ needs review `MAPLAB_Database`: commit `a389a91` (2026-10-06) adds 12,538 counted lines. Add `"MAPLAB_Database@a389a91": "reason"` to `stats/audit_acknowledged.json` once checked.
- ⚠️ needs review `MAPLAB_Database`: commit `be268a5` (2026-07-28) adds 10,308 counted lines. Add `"MAPLAB_Database@be268a5": "reason"` to `stats/audit_acknowledged.json` once checked.
- ⚠️ needs review `MAPLAB_MNE`: commit `599c31e` (2026-11-02) adds 23,513 counted lines. Add `"MAPLAB_MNE@599c31e": "reason"` to `stats/audit_acknowledged.json` once checked.

## Rules

- **Mine** = non-merge commits whose author matches my names or emails, on every branch. Commits that only touch the account-mirroring workflow are housekeeping and excluded.
- **Counted as code** = lines added in source files. Excluded: docs and config, notebook diffs (notebooks count code-cell lines at HEAD instead), data, outputs, binaries, lockfiles, backups and archived copies, static asset dumps, files that declare themselves generated, and code supplied by colleagues or vendored.
- **Flags**: any single commit over 10,000 counted lines or any file over 3,000 lines is flagged until reviewed.
- **Status**: PASS = everything reconciles and every flag is reviewed. WARN = unreviewed flags. FAIL = a repo was unreachable or a ledger does not reconcile.

Fingerprint: `8214cb1757f71703`
