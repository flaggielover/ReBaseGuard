# Cross-branch status index

`main` is a publication snapshot frozen at `1cb45382` (2026-09-13). Research
after that date lives on unmerged branches. This file names, for each research
line, the branch whose tip carries the latest recorded state, so that a fresh
checkout of `main` can find it. It adds no verdict of its own: every status
below is quoted from the record named in the last column, and the record wins
if the two ever disagree.

Snapshot of branch tips: 2026-12-13.

## Authoritative branch per line

| Line | Recorded status | Authoritative branch | Tip | Record |
|---|---|---|---|---|
| K1 (SR/PS1 + CUSUM) | closed by successor adjudication | `p5y-k1-successor-final-assembly` | `7d5cf02b` | tag `p5y-k1-successor-closed` |
| K2, K3 | closed, independently countersigned | `p5y-k2-k3-final-closure` | `df703837` | tag `p5y-k2-k3-closed` |
| K4 | closed by K4R1 successor | `p5y-k4r1-final-closure` | `e88a2885` | tag `p5y-k4-successor-closed` |
| K5 cell 306 | `OPEN / NOT ADOPTED` | `p5y-k5-cell307-rlr-r1` | `b73b9449` | `level4/closure_proofs/p5y_k5_tail_c12r2_cell306_adoption/` |
| K5 cell 307 | `CELL307_CLOSED_UNDER_RLR` (scientific closure only; not K5 closure) | `p5y-k5-cell307-rlr-r1` | `b73b9449` | `level4/closure_proofs/p5y_k5_cell307_rlr_r1/FINAL_REPORT.md` |
| K5 cell 308 | open; route development in progress | `codex/cell308-claude-r5-integration` (PR #3) | `b0d7b472` | `level4/closure_proofs/p5y_k5_cell308_research/registry/ROUTE_REGISTRY.md` |
| K5 cell 309 | open; `R2_HARDENING_REQUIRED` | `codex/p309-i2-root-accounting-dev-20261016` | `37daafac` | `level4/closure_proofs/p5y_k5_cell309_p309_r2_hardening/FINAL_R2_READINESS_REPORT.md` |
| SR K5 | not started; `AUX3_SR_FEASIBILITY_FAIL` | none | - | tag `p5y-k1-sr-o9-aux3-sr-feasibility-fail` |
| P4 successor line (P4X, P4Y, P4Z) | as published in `README.md` | `p4x-feasibility-audit`, `p4y-pilot4-measurement`, `p4z-final-closure` | `19b00645`, `de9c9da3`, `29dc4cf8` | `README.md`, "The P4 successor line" |
| P5X | archival closure record | `p5x-compute-opt-r1` | `c4fc5e7a` | branch tip commit |

The K-line and cell branches fork from `f3cec1e` (2026-09-12) and lack the five
later publication commits on `main`. The P4 and P5X branches are historical
research branches, as `README.md` already states.

## Parallel versions kept as branches

These branches hold alternative versions that conflict with the authoritative
branch of their line. They are kept as they are until the owner decides between
them.

| Line | Branch | Tip | Relation |
|---|---|---|---|
| K5 cell 308 | `codex/cell308-review61-continuation` (draft PR #2) | `3b244277` | Codex repair line; PR #3 states it integrates these repairs and preserves PR #2 as a record |
| K5 cell 308 | `p5y-k5-cell308-mbs-r1-candidate` | `142d97a9` | MBS r1 candidate, stopped before freeze |
| K5 cell 309 | `claude/p5y-k5-cell309-p309-r2` | `501f48cb` | r2 adoption candidate and SF1-A records |
| K5 cell 309 | `claude/p309-q11-recovery-20261005` | `290b6c10` | r1 qualification recovery, `QUALIFICATION_RECOVERY_BLOCKED` |
| K5 cell 309 | `codex/p309-host-continuation-20261015` | `e11577be` | WSL host-control review |
| K5 cell 309 | `codex/p309-wsl-session-dev-20261015` | `c04b4fa9` | WSL session development |

All other branches are fully contained in one of the branches listed above.

## References not on GitHub

- Tag `p5y-k1-sr-ps1-aws-only-assembly-frozen`, cited by commit `15e70072`.
- Frozen commit `4298716d`. The frozen commit present on GitHub is `02cf8968`; whether the two are equivalent is unknown.
- Exactly-once markers `refs/c12r2/cell306-target-consumed` and `refs/p5y-k5-cell307-rlr-r1/target-consumed`.

These are expected to exist only in the owner's local working trees.
