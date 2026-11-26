# QuoriGen AI: Difficulties Faced and Project Challenges

This document combines the former issue audits, remediation notes, H3 failure report, results draft and current issue summary. Older audit items are identified as historical; use the status below for the current project state. The technical plan, commands and full results context are in [PROJECT_PLAN.md](PROJECT_PLAN.md).

## 1. Current verified status

- Latest recorded validation: Python 3.14.6; **70 tests passed and 2 optional tests skipped**.
- Python compilation completed successfully. Pygame startup was smoke-tested with the dummy video driver; that does not verify visual quality or human playability.
- PvAI, round-robin, ablation, 50-position candidate-quality evaluation, CSV audit, and the 480-candidate random-search baseline are implemented.
- No confirmed blocking test or compile failures remain.

### Remaining limitations and optional work

| Item | Status | What is still needed |
|---|---|---|
| Human playtesting | Not recorded | Run the protocol with 3–5 participants; report feedback descriptively. |
| Backup demo video | Not recorded | Capture the approved demo flow as a fallback. |
| Report formatting | Incomplete | Apply the course template and verify all tables against result files. |
| Normal-opening experiments | Optional/exploratory | Run separately from the randomized-opening primary results. |
| Transposition table | Not implemented; optional | Implement and compare cached and uncached search if scope permits. |
| Endgame race shortcut | Not implemented; optional | Define the heuristic and validate it against full search before claiming it. |
| GA weight-loading diagnostics | Optional robustness work | Warn clearly when weights are missing or malformed instead of silently using defaults. |
| ANN agent (AI 5) | Gated extension, not implemented | Start only if core reporting and required work are complete. |
| Search-cost comparison | Evidence gap | Record node counts and elapsed time before claiming a measured Alpha-Beta speedup or meeting the depth-2 timing target. |
| Runtime portability | Partially evidenced | Python 3.14.6 was tested locally; verify dependencies and tests on the course/grading runtime too. |

## 2. Difficulties encountered and how they were addressed

### 2.1 Distinguishing player identity from board seat

Some early summaries counted Player 1 and Player 2 outcomes rather than the named agent's outcomes. With seat-swapped games, this could turn an agent that won every game into an apparent 50/50 result. The experiment summaries were corrected to report from the named agent's perspective. Use that perspective in all future tables.

### 2.2 AI 3 did not meet the H3 strength hypothesis

H3 predicted that depth-2 Minimax with Alpha-Beta and default weights would beat BFS AI 1. The corrected paired experiment used 25 matched opening pairs, with each agent taking each starting side:

| Measure | Result for AI 3 |
|---|---:|
| Wins | 19 |
| Draws | 0 |
| Losses | 31 |
| Games | 50 |
| Win-score rate | 38% |
| Mean paired-score difference as reported | -0.12 |
| Paired permutation p-value | 0.179028 |

The result does not support H3 and is not statistically significant at conventional thresholds. It does not prove that the implementation is broken or that AI 3 is weaker in every configuration. Report it as a negative result; do not keep rerunning until it passes.

Possible explanations remain hypotheses, not established causes: depth-2 horizon effects, candidate-wall omissions, default evaluation weights, AI 1's effective wall policy, or sampling variation. Alpha-Beta score equivalence is tested separately; it does not establish that the evaluation strategy is strong.

If this is investigated, compare effective walls, walls remaining, game length and final path distances before running new games. Predeclare the seed set and stopping rule, preserve the original result, and label any new run as a replication.

The `-0.12` value is the average win-score rate centered at 0.5. Some earlier notes used a different signed paired effect-size convention that would produce a different number. State the definition whenever reporting an effect size; do not mix the two.

The reported permutation p-values are Monte Carlo estimates. State the resampling method and avoid implying precision beyond the number of resamples.

### 2.3 Search cost and candidate move quality

Full wall search is expensive, so Minimax uses a candidate-wall generator. A 50-position benchmark reported zero missed best moves, which is useful evidence but not a proof that no tactical move can be missed. Broader tactical and depth-based comparisons remain useful.

The GA and random-search workloads are also expensive. The completed random-search run evaluated 480 candidates and took about 31,750 seconds (about 8.8 hours). Keep training, selection and held-out seeds separate, and never present the selection score as held-out evidence.

### 2.4 GA selection versus generalization

The GA's fixed selection result was 0.9375 over 48 games. The equal-budget random-search selection result was 0.875 over 48 games. These are selection outcomes, not a significance test between the methods.

The random-search held-out results were 76% against AI 1, 72% against AI 3 default, and 100%, 74% and 80% against Random, AI 1 aggressive and AI 3 path-only respectively. Keep these opponent groups distinct in the report. A fair GA-versus-random-search claim needs matched held-out evaluation of both selected weight sets.

### 2.5 Conflicting and outdated project notes

Several earlier documents described PvAI, experiment runners, Git setup, and the full random-search run as missing. Those statements predate the implementation and are not current status. The detailed audit is retained here as history rather than as an active defect list.

The project also encountered dependency-version friction: older NumPy/Matplotlib pins were not compatible with the newer Python environment, so the manifest was updated. Confirm the installed versions with the course runtime rather than assuming the local Python 3.14.6 environment is identical.

## 3. Phase 7 result snapshot and interpretation

The reported 50-game agent-perspective results are:

| Matchup | Wins | Draws | Losses | Win-score rate |
|---|---:|---:|---:|---:|
| AI 1 vs Random | 50 | 0 | 0 | 100% |
| AI 2 vs AI 1 | 43 | 0 | 7 | 86% |
| AI 3 vs AI 2 | 13 | 1 | 36 | 27% |
| AI 3 vs AI 1 | 19 | 0 | 31 | 38% |
| AI 4 vs AI 3 | 45 | 0 | 5 | 90% |
| AI 4 vs AI 1 | 41 | 0 | 9 | 82% |
| AI 4 vs Random | 50 | 0 | 0 | 100% |

The paired permutation result was `p = 0.000030` for AI 4 vs AI 3 and `p = 0.179028` for AI 3 vs AI 1. The latter is inconclusive and below the planned H3 threshold. Small samples and different pairing designs limit generalization; retain wins, draws and losses separately and use the statistical method matching each experiment.

AI 4's held-out results against HO-1 and HO-2 are reported in the results draft, but a complete H4 comparison also requires AI 3 default against the same opponents on matched seeds and sides. Do not claim H4 is established without that comparison.

## 4. Corrected follow-up plan

1. Complete human playtesting and record the feedback without statistical claims.
2. Record a backup demo and finish the course-formatted report.
3. If investigating H3 further, predeclare the seeds, pair count, depth and stopping rule. Keep the original result and any replication separate.
4. Add node/time benchmarks before claiming Alpha-Beta speed improvements.
5. Compare GA and random-search weights on the same held-out seeds and opponent set before making a comparative generalization claim.
6. Treat normal openings, transposition caching, endgame shortcuts and ANN evaluation as optional work; document clearly if they remain unimplemented.

## 5. Historical findings now resolved

The following items appeared as open issues in earlier audits but were subsequently addressed: PvAI integration; named-agent result summaries; the 50-position candidate-quality run; tactical tests; round-robin and ablation runners; the CSV audit tool; Git repository setup; and the full 480-candidate random-search run. Their completion does not remove the remaining limitations listed in Section 1.
