# QuoriGen AI Project Plan (v6 Technical Specification)

**Course:** CSE366 Artificial Intelligence
**Project:** An intelligent Quoridor game using BFS, Minimax, Alpha-Beta Pruning and a Genetic Algorithm
**Language and tools:** Python 3.10+, Pygame, unittest, NumPy (optional), Matplotlib (graphs)

> This consolidated planning document keeps the complete v6 technical specification. Section 27 adds the current project guide, verified commands, results, delivery checklist, demo/playtest notes and traceability. Section 28 preserves the coding-agent prompt library. For measured difficulties, negative findings and remaining limitations, see [PROJECT_CHALLENGES.md](PROJECT_CHALLENGES.md).

---

## Table of Contents

1. Project Summary and Objectives
2. What Was Missing and What Is Fixed
3. Complete Game Rules
4. Algorithms and Their Roles
5. Evaluation Function
6. Making Minimax Fast Enough
7. AI Versions to Compare
8. Genetic Algorithm Design
9. Experiment Design
10. System Architecture
11. Folder Structure
12. Testing Plan
13. User Interface Requirements
14. Build Order, Schedule and Milestones
15. Risks and Mitigation
16. Report Outline
17. Project Management
18. Final Checklist
19. Scope Tiers, Non-goals and Success Criteria
20. Engineering Notes (Determinism, Multiprocessing, Budget, Commands, Debug Tools)
21. Course Alignment and Traceability
22. Presentation and Demo Plan
23. ANN Extension (AI 5)
24. Appendix A: Pseudo-code
25. Appendix B: Config and File Formats
26. Revision Notes (v3 to v6)
27. Current Project Guide and Status
28. AI-Assisted Development Prompt Library

---

## 1. Project Summary and Objectives

**Main idea.** Build a playable 9x9 Quoridor game (human vs human, human vs AI) with an AI opponent that moves its pawn and places walls strategically, then measure whether each algorithm really helps.

**Objectives**

1. Implement the 9x9 Quoridor board and the full rule set.
2. Use **BFS** to compute shortest paths and to validate that walls never fully block a player.
3. Use **Minimax** to evaluate future moves.
4. Use **Alpha-Beta Pruning** to cut unnecessary search.
5. Use a **Genetic Algorithm (GA)** to tune the evaluation-function weights offline.
6. Compare AI performance with and without pruning and with and without GA, using repeatable experiments.
7. *(Optional extension)* Replace the hand-built linear evaluation with a small **artificial neural network (ANN)** trained from self-play, and compare it with the linear and GA-tuned evaluations (Section 23).

**Core principle.** The GA tunes the weights of the evaluation function. It does **not** replace Minimax. The optional ANN extension likewise replaces **only the evaluation function**; the search stays Minimax with Alpha-Beta. Finish a fully playable, fully tested game before writing any AI.

---

## 2. What Was Missing and What Is Fixed

### 2.1 Fixed in the corrected plan (already included)

| Missing part | Fix |
|---|---|
| Game rules incomplete | 10 walls each, 2-cell walls, jump rules, no overlap or crossing, one action per turn |
| Search too slow (about 128 wall spots per turn) | Only test candidate walls, add move ordering (separate full and candidate generators, Section 6.2) |
| Evaluation incomplete | Win/loss scores and a clear rule for how BFS treats pawns |
| AI 1 not defined, no baseline | AI 1 defined, Random AI added |
| GA details missing | Population, generations, mutation, fitness, training depth |
| Weak experiment design | 50-100 games per match-up, swap first player, fixed seed |
| Report numbering wrong | Renumbered 1-9 |
| No headless mode | Simulator so GA and tests run without Pygame |
| No time plan or risks | Schedule and risk table |

### 2.2 Fixed in this final version (new)

| # | Gap found | Fix in this document |
|---|---|---|
| 1 | Deterministic agents make 50-100 games identical | Seeded random tie-breaking and random opening moves (Section 9.1) |
| 2 | No draw or maximum-turn rule | 200-ply cap, recorded as a draw (Section 3.5) |
| 3 | Random AI badly defined (mostly walls) | 50/50 pawn vs wall rule (Section 7.1) |
| 4 | AI 1 wall rule undefined | Exact wall-choice rule (Section 7.2) |
| 5 | GA overfits to AI 1, noisy fitness, unbounded weights | Opponent pool, secondary fitness term, normalization, clamping, fresh seeds, held-out validation (Section 8) |
| 6 | Python speed underestimated | Caching, profiling, time limit, multiprocessing (Section 6) |
| 7 | AI 2 vs AI 3 fairness unproven | Same generator and ordering plus an equivalence test (Section 6.7) |
| 8 | Evaluation perspective unclear | Always the agent's own point of view (Section 5.2) |
| 9 | Only four features | Four core weights first; centrality deferred and defined correctly (Section 5.3) |
| 10 | Rule details missing | Start rows, first mover, crossing definition, blocked jumps (Section 3) |
| 11 | Redundant minimax and alpha_beta files | One search engine with a flag (Section 11) |
| 12 | Missing tests (apply/undo, generator) | Expanded test plan (Section 12) |
| 13 | No statistics | Confidence intervals and binomial test (Section 9.4) |
| 14 | Difficulty levels unmapped | Easy/Medium/Hard mapping (Section 7.6) |
| 15 | UI details missing | UI requirements (Section 13) |
| 16 | No project management or buffer | Git, roles, buffer week (Sections 14 and 17) |

### 2.3 Fixed in v4 (from the v3 fixes addendum)

| # | Gap found | Fix in this document |
|---|---|---|
| 17 | Redundant `w5` and wrong centrality direction | `w5` removed; centrality defined as higher-is-better and deferred (Section 5.3) |
| 18 | MAX/MIN assumed Player 1 is MAX | `maximizing = (current_player == root_agent)` (Sections 5.6, A.1) |
| 19 | Test "no legal move missing" conflicted with candidate walls | Two generators: complete and candidate (Section 6.2) |
| 20 | Candidate generator quality never measured | Candidate-quality experiment (Section 6.4) |
| 21 | Depth unit unclear | Depth defined as plies (Section 6.1) |
| 22 | Timeout behavior undefined | Iterative deepening, last completed depth only (Section 6.6) |
| 23 | Transposition table missing | Optional, validated cache (Section 6.8) |
| 24 | GA fitness not reproducible; population/fitness mismatch bug | Exact fitness definition and corrected loop (Sections 8.2, 8.3, A.3) |
| 25 | Draws treated as binary outcomes in confidence intervals | Wins, draws, losses reported separately; Wilson on decisive games, bootstrap on win-score rate (Section 9.4) |
| 26 | Paired games treated as unrelated | Paired design with shared opening seeds (Section 9.5) |
| 27 | Random openings not separated from normal play | Two experiment groups (Section 9.1) |
| 28 | Alpha-Beta claim too strong with candidate moves | Qualified report wording (Section 6.7) |
| 29 | Turn-cap tiebreak mixed with normal wins | Cap is a draw; reported separately (Section 3.5) |
| 30 | Search could freeze the Pygame window | Background worker with state snapshot (Section 10.2) |
| 31 | Game state not explicitly defined | `GameState` fields and hashing rules (Section 10.1) |
| 32 | Reproducibility records missing | Metadata list and exact dependency versions (Sections 9.7, 17) |

### 2.4 Fixed in v5 (second gap review)

| # | Gap found | Fix in this document |
|---|---|---|
| 33 | No random-search baseline for the GA | Equal-budget random search (Section 8.6) |
| 34 | Python reproducibility traps | Seeded RNG objects, total move ordering, per-worker seeds (Section 20.1) |
| 35 | Candidate generator vaguely specified | Exact specification with cap K and tie-break order (Section 6.2) |
| 36 | Pawn oscillation until the turn cap | Threefold repetition rule (Section 3.6) |
| 37 | Redundant GA search space, degenerate vectors, noise, no checkpoints | `w1` fixed, three genes, repair rule, noise control, checkpoint/resume (Sections 5.4, 8.1, 8.3, A.3) |
| 38 | No success criteria or hypotheses | Criteria and pre-planned hypotheses (Section 19.3) |
| 39 | Original template items dropped (board situations, GA configurations) | Tactical positions and GA sensitivity runs (Sections 9.8, 8.6) |
| 40 | Missing experiments | Round robin, ablation, GA run variance, depth transfer (Sections 8.6, 9.8) |
| 41 | No human playtesting | Playtest protocol (Section 9.8) |
| 42 | Weak debugging and test tools | Serializer, ASCII printer, fuzz and differential tests (Section 20.6) |
| 43 | Endgame, horizon effect, phase weights not discussed | Endgame shortcut and limitations (Sections 5.7, 5.8) |
| 44 | Search enhancements and MCTS not listed | Future Work row (Section 16) |
| 45 | "Successful wall" undefined | Effective-wall metric (Section 9.3) |
| 46 | No performance budget | Node estimate and per-move target (Section 20.3) |
| 47 | Multiprocessing breaks on Windows/macOS | Spawn-safe pattern (Section 20.2, A.6) |
| 48 | No resource plan or run commands | Games, hours and commands (Sections 20.4, 20.5) |
| 49 | No minimum viable project or non-goals | Must / Should / Could tiers (Section 19) |
| 50 | No traceability, template check, AI declaration, related work | Section 21 |
| 51 | No presentation plan | Section 22 |

### 2.5 Fixed in v5.1 (final corrections addendum)

| # | Gap found | Fix in this document |
|---|---|---|
| 52 | A timeout skipped `undo` and could corrupt the board | `try/finally` around every apply/undo, plus a state-restoration test (Sections 6.6, A.1, 12) |
| 53 | The claim that the path term cannot outweigh one win was wrong | Lexicographic ranking (Section 8.2) |
| 54 | A sign test was used on paired games | The test now follows the design; paired permutation test (Sections 9.4, 9.5, A.9) |
| 55 | AI 3 default was both a training opponent and called "unseen" | Training, benchmark and held-out opponents listed separately (Sections 7.7, 8.3) |
| 56 | Normal-opening experiments were "required" in one place and "Could" in another | One consistent scope: optional and exploratory (Sections 9.1, 19) |
| 57 | Refined 48-game fitness used inconsistently | Role of each fitness value defined; pseudo-code matches (Sections 8.3, A.3) |
| 58 | GA cost estimate ignored the extra evaluations | Corrected totals (Sections 8.4, 20.4) |
| 59 | Diagonal-jump wording could allow a diagonal move through a wall between the pawns | Precise rule (Section 3.4) |
| 60 | "Skip BFS for far walls" was vague and unsafe | Provably safe skip rule (Section 6.5) |

### 2.6 Added in v6

| # | Addition | Where |
|---|---|---|
| 61 | Optional ANN evaluation function (AI 5) with data generation, training, integration, experiments, tests and risks | Section 23, Appendix A.10, Appendix B.4 |
| 62 | Neural-network non-goal narrowed to deep RL and large networks | Section 19.2 |
| 63 | New hypotheses H5-H7 for the extension | Section 19.3 |

---

## 3. Complete Game Rules

### 3.1 Board and coordinates

- Board is 9x9. Cells are `(row, col)` with `row 0` at the top and `col 0` at the left.
- **Player 1** starts at `(8, 4)` (bottom middle). Goal: any cell in `row 0`.
- **Player 2** starts at `(0, 4)` (top middle). Goal: any cell in `row 8`.
- Each pawn starts in the middle of its own edge.
- **Player 1 moves first.** In experiments the starting player is swapped (Section 9).

### 3.2 Turn actions

On each turn a player does exactly **one** action:

1. **Move the pawn** one step up, down, left or right, or
2. **Place a wall** (only if walls remain).

Each player has **10 walls**. Pawn moves are blocked by walls and by the board edge.

### 3.3 Walls

- A wall is **2 cells long**, horizontal or vertical, and sits between cells.
- A wall is identified by `(r, c, orientation)` where `(r, c)` is the intersection point, `r, c` in `0..7`. That gives 64 anchors times 2 orientations, or **128 possible wall spots**.
    - Horizontal wall `(r, c, H)` blocks movement between `(r, c)` and `(r+1, c)` and between `(r, c+1)` and `(r+1, c+1)`.
    - Vertical wall `(r, c, V)` blocks movement between `(r, c)` and `(r, c+1)` and between `(r+1, c)` and `(r+1, c+1)`.
- **Illegal wall conditions:**
    - **Overlap:** same orientation and same anchor, or same orientation with adjacent anchors in the same line (they share a half-wall segment).
    - **Crossing:** same anchor, different orientation (same midpoint).
    - **Out of bounds:** any part leaves the board.
    - **Blocking:** after placement, either pawn has **no path** to any of its goal cells (checked with BFS on the walls-only graph).
    - **No walls left.**

### 3.4 Jump rules

- **Straight jump:** if the opponent is directly adjacent and no wall lies between you and them, and no wall or edge lies behind them, you jump to the cell directly behind them.
- **Diagonal jump:** allowed only when the opponent is adjacent, **no wall lies between you and them**, and a wall or the board edge lies directly behind them (so the straight jump is impossible). Then you may move diagonally to a cell beside the opponent, provided no wall blocks that sideways step. If a wall lies between you and the opponent, you cannot move toward them at all, so neither a jump nor a diagonal move exists in that direction.
- **Both diagonals blocked:** no jump move exists in that direction. The pawn simply cannot move that way.
- A pawn cannot land on the opponent's cell.

### 3.5 Winning, draws and turn cap

- The first pawn to reach any cell on its goal row wins.
- **Turn cap:** the game stops after **200 plies** (100 per player). This is a custom simulation rule, not an official Quoridor rule.
- **A game that reaches the cap is recorded as a draw** (counts 0.5 each in the win-score rate) with `end_reason = turn_cap`.
- Games that end by a pawn reaching its goal are recorded with `end_reason = goal`. **Report capped games separately from goal wins.**
- *Alternative (only if you prefer it):* a shortest-distance tiebreak. If you use it, label the result a **turn-cap tiebreak**, record how many games ended that way, and never merge them with ordinary goal wins without saying so. Pick one approach and use it everywhere.
- The cap is also used in simulation and GA training so no game can run forever.

### 3.6 Repetition rule

Two shallow search agents can shuffle their pawns back and forth until the cap. To keep games meaningful:

- A game is a **draw by repetition** (`end_reason = repetition`) when the same state key (Section 10.1) with the same player to move occurs **three times**.
- Walls are permanent, so repetition is only possible while no wall is placed. Clear the repetition counter every time a wall is placed.
- This is a custom simulation rule, not an official Quoridor rule. Report how many games ended by repetition per match-up.
- Optional: add a small repetition penalty inside the evaluation or search to discourage loops. If you do, document it and test it.

---

## 4. Algorithms and Their Roles

| Algorithm | Role | Priority |
|---|---|---|
| BFS | Shortest path length, route validation for walls | Essential |
| Minimax | Strategic decision making | Main AI |
| Alpha-Beta Pruning | Reduce Minimax search without changing its result | Optimization |
| Genetic Algorithm | Optimize evaluation weights offline | Main optimization |
| Artificial Neural Network | Learned evaluation function for AI 5 | Optional extension (Section 23) |

**Theory to cover in the report:**

- **BFS:** queue-based search, shortest path on an unweighted grid.
- **Minimax:** MAX and MIN players, game tree, evaluation function, depth-limited search.
- **Alpha-Beta:** alpha and beta bounds, branch cutting, why it returns the same value as Minimax, best-case complexity improvement with good move ordering.
- **Genetic Algorithm:** population, fitness, selection, crossover, mutation, elitism, best-weight selection.
- **Artificial Neural Network (extension):** neuron, multilayer perceptron, activation functions, loss, backpropagation, gradient descent and Adam, overfitting and validation.

---

## 5. Evaluation Function

### 5.1 Formula

```
E(s) = w1 * D_opp  -  w2 * D_AI  +  w3 * W_AI  -  w4 * W_opp
```

- `D_AI`, `D_opp`: shortest path length to goal (BFS) for the agent and its opponent.
- `W_AI`, `W_opp`: walls remaining.
- **Terminal states (agent's perspective):**
    - Agent win: `+WIN_SCORE + remaining_depth`, so faster wins are preferred.
    - Agent loss: `-(WIN_SCORE + remaining_depth)`, so slower losses are preferred.
    - Draw (including a turn-cap draw): `0`, or another explicitly documented neutral value.
    - `WIN_SCORE = 1,000,000`.
- For path length, BFS **ignores the opponent pawn** (simpler and faster). Jumps are only used in real move generation.
- Higher score is better for the agent. **Keep this sign rule identical in every file.**

### 5.2 Perspective rule (important)

The evaluation is always computed **from the point of view of the agent that is searching**, not from the point of view of the player to move. An agent playing as Player 1 and as Player 2 must use the same function with its own and its opponent's data swapped. Write one unit test that evaluates a mirrored position and checks the score is identical. The MAX/MIN rule for the search itself is in Section 5.6.

### 5.3 Features: start with four, add centrality only later

- **First implementation:** use only the four core weights `w1..w4`. `w1` is fixed at 1 (Section 5.4), so the GA chromosome has **three genes**: `[w2, w3, w4]`.
- **Removed:** the earlier optional term `w5 * (D_opp - D_AI)` is **redundant**, because the core formula already contains both path distances. It is not used and is not part of the GA chromosome.
- **Centrality (optional, only after the baseline AI and GA pipeline work):** the earlier definition (distance from the center column, lower is better) would reward moving *away* from the center if added with a positive weight. If you test it, define a score where **higher means better**, for example:

```
Centrality = -abs(col - 4)        # higher (closer to 0) is better
E(s) = w1*D_opp - w2*D_AI + w3*W_AI - w4*W_opp + w5*Centrality
```

Document the exact formula and write a test that checks its direction (a more central pawn must give a higher centrality score).

### 5.4 Weight constraints

Only the **ratios** of weights matter: multiplying all weights by the same constant gives identical play. That would make the GA search space redundant, so:

- **Fix `w1 = 1`** and let the GA evolve only `w2, w3, w4`.
- Clamp every evolved weight to `[0, 10]`.
- **Repair rule for degenerate vectors:** after crossover and mutation enforce `w2 >= 0.1` (an agent that ignores its own path length is not meaningful) and clamp. With `w1 = 1` an all-zero vector cannot occur.
- Report weights as they are stored (already normalized by `w1`).

### 5.5 Default baseline weights

Use a hand-tuned set, for example `[1.0, 1.0, 0.3, 0.3]`, as the weights for AI 3. This gives the GA a fair "before" comparison.

### 5.6 Search perspective (MAX and MIN)

At every search node, whether the node is maximizing is decided by **whose turn it is relative to the root agent**, never by assuming Player 1 is MAX:

```python
maximizing = (state.current_player == root_agent)
```

Pass `root_agent` through the search (or store it in a search context object). The evaluation function always returns a score from the root agent's perspective. Test this with the same agent playing as Player 1 and as Player 2.

### 5.7 Endgame shortcut (optional)

When **both players have no walls left**, nobody can change the paths any more, so the game is a pure race. Ignoring pawn interaction (blocking and jumps), the player to move wins if `D_mover <= D_other`.

- Use this as a fast terminal evaluation in search (return a large win or loss score) instead of searching further.
- Because pawns can still block or jump over each other, treat it as a **heuristic**, not an exact solution. Validate it against full search on about 100 sampled endgames and report the disagreement rate.
- If one side still has walls, do not use the shortcut.

### 5.8 Known limitations of the evaluation (state them in the report)

- **Horizon effect:** a shallow search can make a pointless wall look good because the real consequence lies beyond the depth limit.
- **BFS ignores the opponent pawn,** so distances are approximations near the pawns.
- **Fixed weights in all game phases:** opening and endgame may want different weights. Phase-dependent weights are Future Work.
- **Small feature set:** only path lengths and wall counts. Mobility or blocking-potential features are Future Work.

### 5.9 Pluggable evaluators

`evaluation.py` exposes one interface, `evaluate(state, root_agent)`, with two implementations: the **linear evaluator** (Section 5.1, weights from `config.py` or `weights.json`) and the optional **ANN evaluator** (Section 23). Search, move generation, ordering, terminal scores and the perspective rule (Section 5.6) are identical for both, so any strength difference comes only from the evaluation.

---

## 6. Making Minimax Fast Enough

### 6.1 Search depth means plies

Depth is counted in **plies (individual actions)**, everywhere: configuration, experiments, GA training and the report.

- Depth 1 = one action.
- Depth 2 = two actions, normally one by each player.
- Depth 3 = three actions.

### 6.2 Two move generators

The earlier plan restricted wall candidates but also required a test that "no legal move is missing". Those two requirements conflict, so use two separate functions:

```python
generate_all_legal_moves(state)    # reference: every legal pawn move and every legal wall
generate_candidate_moves(state)    # faster: strategically selected subset
```

Requirements:

- `generate_all_legal_moves()` returns every legal pawn move and every legal wall placement.
- `generate_candidate_moves()` returns a subset chosen for speed.
- Every candidate move must be legal.
- Every legal pawn move must be in the candidate set.
- Candidate walls may be a subset of all legal walls: walls adjacent to either pawn, or on or next to the opponent's shortest path.

Use the complete generator as the reference for tests and selected benchmark positions. Use the candidate generator for normal fast search.

**Candidate generator specification** (so every team member implements the same thing):

1. **Pawn moves:** all legal pawn moves including jumps (always included).
2. **Reference path:** take the opponent's BFS shortest path. BFS must use a **fixed neighbor order** (up, down, left, right) so the same path is returned every time. Optional variant (measure it in Section 6.4): use the union of **all** shortest paths when several tie.
3. **Wall pool:** every legal wall (both orientations) that blocks a step of that path, plus every legal wall touching the four cells around either pawn.
4. **Scoring and cap:** score each wall in the pool by `(D_opp_after - D_opp) - (D_AI_after - D_AI)`. Keep at most **K walls** (default `K = 16`, configurable). Walls with a negative score are dropped unless fewer than 4 walls remain.
5. **Total order for ties:** sort by score (high to low), then orientation (H before V), then row, then column. The order must never depend on set or dict iteration.
6. If the agent has no walls left, the candidate set is just the pawn moves.

### 6.3 Speed techniques

- **Move ordering:** pawn moves along the shortest path first, then walls that increase the opponent's path the most. Good ordering makes Alpha-Beta cut far more branches.
- **Depth limit:** default depth 2-3 plies. Use **depth 2 during GA training**.
- **Apply/undo** moves instead of copying the whole board at each node.
- **Count nodes** in both Minimax and Alpha-Beta for the comparison.

### 6.4 Measure the quality of the candidate generator

Do not assume that walls near the pawns or on the current shortest path are always enough. Run this experiment:

1. Select representative game states (early, middle, late game).
2. Search each state with **all legal moves** at a manageable depth.
3. Search the same states with **candidate moves**.
4. Compare the selected move and the evaluation score.
5. Record how often candidate generation excludes the best move found with the complete generator.

The candidate generator is a speed/quality trade-off, not a guarantee of finding the best move in the full legal game tree. Report the miss rate in the results.

### 6.5 Python speed plan

Every candidate wall needs BFS legality checks for both pawns at every node. Plan for this from the start:

- **Cache** legality checks and shortest distances keyed by the wall set and pawn position.
- **Profile early** (`cProfile`) and optimize BFS (flat arrays, precomputed neighbor tables, bitmasks if needed).
- **Skip the BFS only when it is provably safe:** if a wall blocks no edge of either pawn's current shortest path, those paths are still intact, so the wall cannot disconnect either pawn and is legal without a full BFS. Cache the shortest paths per state to make this check cheap. Do not use a vague rule such as "far from the paths".
- **Multiprocessing** for GA training: evaluate individuals in parallel with `multiprocessing.Pool`.
- Measure the **time per game at depth 2** in Week 4, before designing the GA budget.

### 6.6 Timeout behavior (iterative deepening)

For time-limited play (for example 2 seconds per move in human games):

1. Search depth 1 and save its best move.
2. Continue to depth 2, then 3, and so on while time remains.
3. After each **fully completed** depth, store its best move.
4. If the time limit is reached, return the best move from the **last completed depth**.
5. Never use a partially completed iteration as if it were complete, and always return a legal move.

```python
def choose_move(state, root_agent, time_limit):
    deadline = now() + time_limit
    best_move = first_legal_move(state)          # safe fallback
    depth = 1
    while depth <= MAX_DEPTH:
        try:
            move = search_root(state, depth, root_agent, deadline)   # raises SearchTimeout
        except SearchTimeout:
            break                                 # discard the partial iteration
        best_move = move
        depth += 1
    return best_move
```

For fixed-depth experiments (depth 1, 2, 3 comparisons) turn the time limit off so results are not affected by machine speed.

**State safety on timeout.** Every `apply` must be paired with an `undo` inside a `try/finally`, in the recursive search **and** at the root of each iteration. If `SearchTimeout` is raised, the `finally` block restores the state and the exception then propagates (do not catch and suppress it inside the search). Update `alpha`, `beta` and the pruning check only **after** the recursive call returns successfully. Test it (Section 12): force a timeout mid-search and confirm the complete state (positions, walls, wall counts, current player, game status, ply count, hash) is identical to the state before the search.

### 6.7 Fair AI 2 vs AI 3 comparison

- AI 2 and AI 3 must use the **same move generator, same ordering and same evaluation**. They differ **only** in pruning.
- Add a test that for many positions (at least 200 sampled from real games) both return the **same minimax score**. Compare scores, not moves, because ties may choose different moves.
- Report nodes, time per move and the node reduction ratio.
- **Report wording.** When candidate generation is enabled, the search is over a restricted tree. Use this sentence:

> Alpha-Beta produces the same minimax score as standard Minimax over the same generated candidate-move search tree, while reducing the number of nodes evaluated.

Do not claim that this proves an optimal move in the complete Quoridor game tree.

### 6.8 Transposition table (optional, later)

Only after basic Minimax and Alpha-Beta are correct, consider caching searched states. An entry holds:

- A reliable state hash/key (Section 10.1).
- The search depth.
- The evaluation score.
- The best move, if available.
- The bound type: exact, lower bound or upper bound.

With Alpha-Beta, **never treat a bound as an exact score**. Validate the cached search against the same search without the table (equal scores on the test positions) before relying on it. This is an optional optimization, not a prerequisite for the first working AI.

---

## 7. AI Versions to Compare

| Version | Algorithms | Behavior |
|---|---|---|
| Random AI | None | Baseline (Section 7.1) |
| AI 1 | BFS | Shortest path plus rule-based walls (Section 7.2) |
| AI 2 | BFS + Minimax | Default weights, no pruning |
| AI 3 | BFS + Minimax + Alpha-Beta | Same result as AI 2 but faster |
| AI 4 | AI 3 + Genetic Algorithm | GA-trained weights loaded from `weights.json` |

### 7.1 Random AI (baseline)

There are roughly 100+ legal walls but only 2-5 pawn moves, so a uniform choice would place walls almost every turn and be a trivial opponent. Define it as:

- With probability **0.5**, move the pawn to a random legal pawn move.
- Otherwise place a random legal wall (if none or no walls left, move the pawn).

### 7.2 AI 1 (BFS strategy)

1. Compute `D_AI` and `D_opp` with BFS.
2. If walls remain and `D_opp < D_AI` (the opponent is strictly closer):
   - Among legal candidate walls, pick the one maximizing `(D_opp_after - D_opp) - (D_AI_after - D_AI)`.
   - Only place it if that gain is at least 1. Break ties randomly (seeded).
3. Otherwise move one step along the shortest path (random seeded tie-break among equal paths).

### 7.3 AI 2 (Minimax)

Depth-limited Minimax with the evaluation function and default weights. Same candidate walls and ordering as AI 3.

### 7.4 AI 3 (Minimax + Alpha-Beta)

Same as AI 2 with Alpha-Beta enabled. Must return the same score as AI 2.

### 7.5 AI 4 (GA-trained)

Same as AI 3 but loads the best weights from `weights.json`.

### 7.6 Difficulty levels (for the menu)

| Level | Agent |
|---|---|
| Easy | Random AI or AI 1 |
| Medium | AI 3, depth 2 |
| Hard | AI 4, depth 3 |

### 7.7 Opponent roles: training, benchmark and held-out

An opponent that was used during training is **not** unseen. Keep three lists and never mix them:

| Role | Opponents | Used for |
|---|---|---|
| **Training opponents** | AI 1; AI 3 with default weights | GA fitness (initial evaluation, refinement, final selection) |
| **Benchmark opponents (seen)** | The same two: AI 3 default and AI 1 | Reporting: "performance against a known opponent on **unseen seeds**" |
| **Held-out opponent types (unseen)** | Random AI; **Wall-Rusher** (AI 1 variant that places the best legal wall with gain of at least 1 whenever it has walls, otherwise follows the shortest path); **AI 3 Alt-Weights** (depth 2, hand-set weights such as `[1.0, 1.5, 0.1, 0.1]`) | Generalization claim only (hypothesis H4); never used in training, refinement, selection or any tuning |

Rules:

- Define the held-out variants **before training** and do not change them after seeing results. Do not tune GA settings on held-out results.
- AI 2 plays the same moves as AI 3 default, so it is not a distinct strategy and does not count as a held-out opponent.
- Random AI only shows basic competence; the two variants are the meaningful generalization test.
- Keep the games and results against held-out opponents in separate CSV rows (`opponent_role`, Appendix B.3).
- **Seeds are a separate matter.** Four seed sets exist: *training* (new each generation), *refinement* (independent games, Section 8.3), *selection* (fixed) and *held-out* (fixed, used only for final reporting). "Unseen seeds" tests new conditions against a known opponent; "unseen opponents" tests different strategies. Say which one each result shows.

### 7.8 AI 5 (optional extension)

| Version | Algorithms | Behavior |
|---|---|---|
| AI 5 | BFS + Minimax + Alpha-Beta + **ANN evaluation** | Same search, candidate generator, ordering and depth as AI 3 and AI 4; only the evaluator differs (Section 23). Loads `ann_weights.npz`. |

AI 5 is compared with AI 3 (default linear weights) and, more importantly, with AI 4 (GA-tuned linear weights).

---

## 8. Genetic Algorithm Design

### 8.1 Settings

| Item | Value |
|---|---|
| Individual | Weight list `[w2, w3, w4]` (`w1` fixed at 1, so three genes) |
| Population size | 24 (range 20-30) |
| Generations | 20 (range 15-30), with early stop after 5 generations without improvement |
| Games per individual | 16 (range 10-20), half as first player |
| Training depth | 2 plies, headless, no GUI |
| Selection | Tournament (size 3) plus elitism (keep top 2) |
| Crossover | Blend crossover (BLX-0.5) or one-point |
| Mutation | Gaussian noise (sigma about 10% of range), per-gene rate 10-20% |
| Constraints | Clamp each weight to `[0, 10]`; enforce `w2 >= 0.1` (Section 5.4) |
| Output | Best weights in `weights.json` plus a log of every generation |

### 8.2 Fitness (lexicographic ranking)

Compute two numbers per individual over its games:

```
win_score_rate = (wins + 0.5 * draws) / total_games

path_adv_game  = clip(D_opp_end - D_AI_end, -10, +10) / 10      # one value per game, in [-1, +1]
path_adv       = mean(path_adv_game over all games)
```

- `D_AI_end`, `D_opp_end` are the BFS distances at the final position of each game (0 for the player who reached the goal).
- **Rank individuals lexicographically** with the key `(win_score_rate, path_adv, -stable_id)`, higher is better:
  1. Higher `win_score_rate` always wins.
  2. If the win-score rates are equal, the higher `path_adv` wins.
  3. If both are equal, the deterministic stable ID breaks the tie (the individual's creation index).
- This **guarantees** that path advantage can never make an individual with a lower win-score rate outrank one with a higher rate. A single weighted sum would not give that guarantee: with a coefficient `c` and `path_adv` in `[-1, 1]`, the secondary term can differ by `2c` between two individuals. For 16 games with half-point draws the smallest primary difference is `0.5 / 16 = 0.03125`, so a weighted formula would need `c < 0.015625`. Lexicographic ranking avoids the question and is easier to explain and test.
- **No game-length term** in the first version. A short loss is not a good outcome. Add a length term later only if its behavior is explicitly defined and tested, and then reward only faster **wins**.
- The clip range (10) is a suggested default. Fix it before training and record it in `weights.json`.
- Tournament selection, elite selection and the final choice all compare these keys.

### 8.3 Fair comparison, no overfitting, and the corrected GA loop

- **Opponent roles** are defined in Section 7.7. Training uses AI 1 and AI 3 default. Held-out opponent types are never used before the final report.
- **Same conditions within a generation:** every individual in one generation plays the same opponents and the same seeds.
- **Fresh seeds across generations** are allowed, but fitness values from different seed sets are **not comparable with each other**. Elites are carried into the next generation and re-evaluated there on the new seeds before being compared with new individuals.
- **Four separate seed sets:**
    1. *Training seeds* (new each generation): 16 games per individual.
    2. *Refinement seeds* (new each generation): 48 additional games that are **independent** of the training games (no game repeated).
    3. *Selection seeds* (fixed): used once at the end to choose the final weights from the best-of-generation candidates.
    4. *Held-out seeds* (fixed): never used for training, refinement or selection; used only for the final report.
- **Which fitness value is used where:**

| Purpose | Fitness used |
|---|---|
| Initial population evaluation | 16-game training key for every individual |
| Tournament parent selection | The same 16-game key for **every** individual (all compared under identical conditions) |
| Choosing the 2 elites and each generation's best | Independent 48-game refinement key, computed for the top 6 by the 16-game key and compared only among those 6 |
| Final candidate selection | 48-game key on the fixed selection seeds, for all candidates (best-of-generation list plus final population) |
| Final reporting | Held-out seeds: benchmark opponents (unseen seeds) and held-out opponent types (unseen opponents) |

- **Why the refined value is not copied back into tournament selection.** The top 6 were picked *because* they scored high on 16 noisy games, so a fresh 48-game score usually falls back toward the average (regression to the mean). If those lower, honest values were mixed with the other individuals' 16-game values, the best individuals would look worse than they are. So the refinement is used only to choose elites and the generation's best, using independent games. If you prefer the alternative (use refined values for parent selection too), give **every** individual the same number of games so the comparison stays fair.
- **Fix the population/fitness bug.** The fitness list belongs to the *old* population. After creating `elites + children` it must not be paired with the new individuals. Every fitness value must stay tied to the exact individual and evaluation conditions that produced it. The corrected loop is in Appendix A.3.
- Compare against **AI 3 with default weights** and the random-search baseline (Section 8.6) so "GA helps" has fair baselines.

### 8.4 Cost estimate

Example for one GA run:

- Training: 24 individuals x 20 generations x 16 games = 7,680 games.
- Refinement: top 6 x 48 games x 20 generations = 5,760 games.
- Final selection: about 44 candidates x 48 games = about 2,100 games.
- **Total: about 15,500 games.** At 2 seconds per game (an assumption) that is about 8.6 hours on one core, or about 2 hours on 4 cores with `multiprocessing`.

Measure real game time first, then reduce population, generations, refinement games or `K` if needed. Running overnight is acceptable.

### 8.5 Expected honest outcome

If the GA shows no improvement, report it honestly and discuss why (only 3 free weights, noisy fitness, strong default weights).

### 8.6 Noise control, checkpoints, baselines and extra GA experiments

**Noise.** With 16 games per individual the standard error of a win rate near 50% is about `sqrt(0.25 / 16) = 0.125`. Two individuals must differ by a lot before the ranking is reliable. Mitigations:

- All individuals in a generation play the **same seeds** (already required).
- Re-evaluate the **top 6** of each generation on **48 independent games** (the refinement seeds) and use that result only to choose the elites and the generation's best (Section 8.3, Appendix A.3). Tournament selection keeps using the 16-game key for everyone.
- Use more games for the final selection (Section 8.3 selection seeds).

**Checkpointing.** Save a checkpoint after every generation (population, fitness, generation number, RNG state, run id) to `checkpoints/`. `train.py --resume` must continue from the last checkpoint, so a crash at hour 3 does not lose the run.

**Baselines and extra experiments:**

1. **Random-search baseline (Should).** Sample the same number of random weight vectors as the GA evaluated (same game budget, same opponents, same seeds), keep the best by the same fitness, and compare it with the GA result on the held-out seeds. This shows whether the *GA* helped or whether *any* tuning would have.
2. **Independent GA runs (Could).** Run 3-5 GA runs with different master seeds. Report whether the weight ratios converge and how much the final win rates vary.
3. **Sensitivity (Could).** Compare population 12 vs 24 and mutation rate 5% vs 15%. This covers the original template's "different GA configurations".
4. **Depth transfer (Could).** Weights trained at depth 2 are tested at depth 3 against AI 3 (default weights) at depth 3.


---

## 9. Experiment Design

### 9.1 Opening groups: randomized (required) and normal (optional)

Deterministic agents would replay the same game every time, so variety is needed. But random opening moves are not chosen by the tested AI. Label both groups separately in the CSV and the report:

1. **Randomized openings (required, primary).** The first 2 plies per side (4 plies total) are seeded random legal pawn moves. Ties among equal-score moves are broken with the seeded RNG. **All primary hypotheses (H1-H4) and all success criteria are evaluated in this group.** GA training also uses randomized openings.
2. **Normal openings (optional, exploratory, Could tier).** The agents choose every action from the first move. Variety comes only from seeded tie-breaking, so many games can be near-identical and the effective sample size can be smaller than the game count. Treat any result as exploratory. **Project success does not depend on this group.**

If you later decide the normal-opening group is required, change **all** of the following together: move it to Should in Section 19.1, add a primary hypothesis for it, add its games to Section 20.4 and the schedule, and add it to the success criteria. Do not leave it required in one place and optional in another.

Use one master seed per experiment and a per-game seed derived from it (`seed + game_index`). Log all seeds in the CSV.

### 9.2 Match-ups

- AI 1 vs Random, AI 2 vs AI 1, AI 3 vs AI 2 (equivalence and speed), AI 3 vs AI 1, **AI 4 vs AI 3 (default weights)**, AI 4 vs AI 1, AI 4 vs Random.
- **50-100 games per match-up**, with the starting player swapped in half of the games because the first player has an advantage.
- **Opponent status (Section 7.7).** AI 4 vs AI 3 default and AI 4 vs AI 1 test **unseen seeds against known opponents**. AI 4 vs Random, Wall-Rusher and AI 3 Alt-Weights test **unseen opponents**. Report them in separate rows.

### 9.3 Metrics

- Wins, draws and losses; win-score rate; average time per move; nodes explored; walls placed; average game length.
- **Effective walls:** a wall is *effective* when it raises the opponent's shortest path by more than it raises the agent's own (`(D_opp_after - D_opp) - (D_AI_after - D_AI) >= 1`). Report walls placed and the fraction that were effective. This replaces the vague "successful wall placement".
- Games ended by `turn_cap` and by `repetition` (reported separately from goal wins).
- Results at **depth 1, 2 and 3 plies**.
- Node comparison for Minimax vs Alpha-Beta on the **same fixed set of positions** (at least 50).
- Candidate-generator miss rate (Section 6.4).
- Save everything to CSV in `results/` and draw graphs (win-rate bars, nodes vs depth, time vs depth, GA fitness per generation).

### 9.4 Statistics: match the test to the design

A Wilson interval is correct for a binary outcome. Draws scored as 0.5 are not binary, and paired games are not independent observations. Pick the analysis from how the games are organized.

For **every** match-up report:

- Number of games (and number of pairs or matched conditions, if paired).
- Wins, draws and losses separately.
- Mean score (win-score rate) = `(wins + 0.5 * draws) / total_games`, with win = 1, draw = 0.5, loss = 0.
- Number of **decisive** games (wins + losses).
- The test used and **why it matches the design**.
- Effect size and an uncertainty interval.

| Design | Test and interval |
|---|---|
| **Paired** (head-to-head with swapped sides and the same opening seed; or two agents against the same opponent under matched seeds and sides) | **Paired permutation (sign-flip) test** on the per-pair score differences (Appendix A.9). Effect size = mean pair difference with a bootstrap 95% interval over the pairs. |
| **Independent** (games not matched into pairs) | Binomial test on decisive games against 50%, stating that draws are excluded from that calculation and reporting the draw count. Wilson 95% interval for `wins / (wins + losses)` with the number of decisive games. |
| Win-score rate with draws, any design | Bootstrap 95% interval (resample games, or pairs if paired), or report descriptively. Do not call it a Wilson interval. |

- Never describe an independent binomial test as the analysis of paired outcomes.
- The hypotheses H1-H4 (Section 19.3) are the **primary** tests. Everything else is exploratory. If you report several primary tests, say so and consider a Holm correction.
- If the interval includes the null value, say the difference is not significant.

### 9.5 Paired comparisons (how to build the pairs)

For important comparisons such as AI 4 vs AI 3 default:

- A **pair** = two games with the **same opening seed** and the same opponent configuration, with the **starting player swapped** (agent A moves first in one game and second in the other).
- Score each game for agent A (win = 1, draw = 0.5, loss = 0). The pair's difference is `d = score(A, game 1) + score(A, game 2) - 1`, which lies in `[-1, +1]`. Under the null hypothesis that the agents are equal, `d` is symmetric around 0, so the sign-flip permutation test is valid.
- For comparing two agents against a **common** opponent (for example AI 4 and AI 3 default against Wall-Rusher), a matched condition is the same seed and the same side; the difference is the score of one agent minus the score of the other under that condition.
- Store each game's result with a `pair_id` so the pairs can be rebuilt. Report pairs won, tied and lost by each agent as well.
- Use at least 25-50 pairs for H1. With very few pairs, the exact permutation test (all `2^n` sign flips) is still valid but has low power.

### 9.6 Questions the report must answer

1. Does Alpha-Beta reduce nodes and time while giving the same minimax score (over the same candidate tree)?
2. How often does the candidate generator miss the best move?
3. Does the GA raise the win rate on unseen seeds against known opponents, and against held-out opponent types (randomized openings; normal openings only if that optional group was run)?
4. How do depth (in plies) and wall usage affect results?
5. Does the GA beat an equal-budget random-search baseline (Section 8.6)?
6. What limits were observed?

### 9.7 Reproducibility record

Save in the README or in a metadata file next to the results:

- Python version, operating system, CPU model and core count, number of worker processes, exact dependency versions, git commit hash.
- Search depth (plies) and time limit (experiments use fixed depth with no time limit).
- Master seed and per-game seeds; `PYTHONHASHSEED` value (Section 20.1).
- Whether candidate or complete move generation was used, and the value of `K`.
- Whether openings were randomized.
- GA training, selection and held-out validation seed sets, and the GA run id.

### 9.8 Additional experiments

| Experiment | What to do | Tier |
|---|---|---|
| **Tactical positions** (the template's "different board situations") | 10-20 hand-made positions saved with the serializer (Section 20.6): win in one move, must-block, forced jump, avoid self-blocking walls, wall-legality traps. Each has an expected move or an acceptable set. AI 1-4 should pass them. | Should |
| **Round robin** | All five agents at fixed depth 2, 100 games per pair (50 per colour). Report a win-score matrix and an overall ranking. | Should |
| **Evaluation ablation** | AI 3 with one weight set to 0 at a time (and the full default) against AI 3 default. Shows what each term contributes. | Should |
| **Human playtest** | 3-5 classmates each play Easy, Medium and Hard once. Record result, perceived difficulty (1-5) and UI problems. Check that perceived difficulty increases. Report as anecdotal, not statistical; keep players anonymous. | Should |
| **Normal-opening group** | Repeat the main match-ups with normal openings (Section 9.1). Exploratory only. | Could |
| **ANN extension experiments** | Model quality, AI 5 strength, cost, ablations (Section 23.8). | Extension |

### 9.9 Planned hypotheses

State the main hypotheses before running experiments (Section 19.3). Treat every other comparison as **exploratory** and say so. This avoids presenting a lucky result among many match-ups as a finding.

---

## 10. System Architecture

```
User Interface (Pygame display, controls, menu, AI worker)
        |
Quoridor Game Engine (board, rules, legal moves, win detection)
        |
BFS Pathfinding (shortest path, wall validation)
        |
Minimax + Alpha-Beta (move generators, ordering, evaluation)
        |
Genetic Algorithm (offline training -> weights.json)
```

The GA runs in a separate training phase. The AI loads the optimized weights during normal play. Experiments run through the headless simulator, with no Pygame.

### 10.1 Explicit game-state definition

A complete search state contains at least:

```python
class GameState:
    p1_position
    p2_position
    walls              # set or bitmask of placed walls
    p1_walls_left
    p2_walls_left
    current_player
    game_status        # ongoing, p1_won, p2_won, draw
    ply_count
```

Design decision: `move_history` is stored by the game engine or UI, **not** inside the state used by search.

Rules:

- **Apply/undo restores every search-relevant field**, including `current_player`, `game_status`, wall counts and `ply_count`.
- The **state hash** includes every field that can affect legal moves or evaluation: both positions, the wall set, both wall counts, `current_player` and `game_status`. Include `ply_count` if the turn cap is checked inside search; otherwise document that it is excluded.
- A Zobrist-style hash (XOR of random keys, updated incrementally in apply/undo) is a good fast choice.
- Test that the hash changes when a search-relevant field changes and returns to its original value after apply then undo.

### 10.2 Keeping Pygame responsive during AI search

Do not run a long search directly inside the Pygame event loop, or the window will freeze.

- Run the search in a **background worker** and keep the event loop running.
- Show an **"AI thinking..."** indicator.
- **Block user actions** that would change the game state while the AI searches.
- Pass the worker a **stable snapshot (copy) of the state**. The worker must never mutate the live game state.
- Return the chosen move to the main loop, then **validate it against the current state** before applying it.
- Handle timeout, worker failure and game cancellation (for example the player pressing Back or closing the window) safely: fall back to the last completed iteration's move or any legal move.
- **Practical note:** Python threads share the GIL, so a heavy search in a `threading.Thread` can still make the UI stutter. Prefer a separate process (`multiprocessing.Process` with a queue) or keep the search short with the time limit from Section 6.6. Test responsiveness at the deepest setting you offer.

---

## 11. Folder Structure

```
QuoriGen_AI/
  game/
    board.py             # 9x9 board
    state.py             # GameState fields and state hash (Section 10.1)
    rules.py             # pawn moves, jumps, wall legality
    player.py            # player and pawn info
    game_engine.py       # turns, win/draw detection, turn cap, repetition, move history
    move.py              # Move and Wall classes, apply and undo
  algorithms/
    bfs.py               # shortest path, reachability (fixed neighbor order)
    search.py            # Minimax, use_alpha_beta flag, node counter, root_agent, iterative deepening
    evaluation.py        # evaluation function, weights, endgame shortcut (optional)
    move_generator.py    # generate_all_legal_moves, generate_candidate_moves, move ordering
    transposition.py     # optional, added only after search is correct
  agents/
    random_agent.py      # baseline
    bfs_agent.py         # AI 1
    minimax_agent.py     # AI 2 (use_alpha_beta=False)
    alphabeta_agent.py   # AI 3 (use_alpha_beta=True)
    ga_agent.py          # AI 4, loads weights.json
    variants.py          # held-out opponents: Wall-Rusher, AI 3 Alt-Weights (validation only)
    ann_agent.py         # AI 5 (extension): AI 3 search with the ANN evaluator
  genetic_algorithm/
    population.py, fitness.py, selection.py,
    crossover.py, mutation.py, train.py        # train.py supports --resume
    random_search.py     # equal-budget random-search baseline
  ann/                   # optional extension (Section 23)
    features.py          # 13 agent-perspective features
    network.py           # NumPy MLP: forward, backward, Adam
    dataset.py           # self-play data generation, split by game
    train_ann.py         # training, early stopping, baselines, metrics
    evaluator.py         # ANNEvaluator: evaluate(state, root_agent)
  interface/
    display.py, controls.py, menu.py   # PvP, PvAI, difficulty, AI-vs-AI spectator mode
    ai_worker.py                       # background AI search, state snapshot
  experiments/
    simulate.py            # headless AI vs AI games
    compare.py             # win/draw/loss, time, nodes, tables and graphs
    stats.py               # Wilson, bootstrap, binomial, paired permutation test
    candidate_quality.py   # candidate vs complete generator (Section 6.4)
    round_robin.py         # all agents against each other
    ablation.py            # one evaluation term removed at a time
    ann_compare.py         # AI 5 vs AI 3 / AI 4, cost and ablation runs (extension)
  tools/
    serialize.py           # state <-> text, used by tests and bug reports
    ascii_board.py         # print a state in the terminal
  data/
    tactical_positions.json
    benchmark_positions.json
    ann/                   # generated self-play shards and split lists (not committed if large)
  ann_weights.npz          # trained ANN parameters (extension)
  ann_meta.json            # architecture, features, scale, seeds, data hash, git commit
  checkpoints/             # GA checkpoints
  results/                 # CSV logs, graphs, metadata
  docs/                    # consolidated project documentation
    PROJECT_PLAN.md
    PROJECT_CHALLENGES.md
  weights.json             # best GA weights
  tests/
    test_rules.py, test_bfs.py, test_jump.py, test_wall_blocking.py,
    test_apply_undo.py, test_state_hash.py, test_serialization.py,
    test_move_generator.py, test_candidate_generator.py,
    test_evaluation.py, test_search_perspective.py, test_equivalence.py,
    test_timeout.py, test_stats.py, test_repetition.py, test_endgame.py,
    test_tactical.py, test_fuzz.py, test_differential.py,
    test_ga.py, test_determinism.py, test_ai.py,
    test_ann_features.py, test_ann_network.py, test_ann_dataset.py, test_ann_evaluator.py,   # extension
    test_transposition.py   # only if implemented
  main.py, config.py, requirements.txt
```

**Design decision:** `search.py` contains one search routine with a `use_alpha_beta` flag. This replaces the earlier separate `minimax.py` and `alpha_beta.py`, so AI 2 and AI 3 differ only by that flag and the comparison is fair. If your course wants a separate `alpha_beta.py`, keep it as a thin wrapper.

**Dependency flow:** `main.py` -> `interface/` -> `game/` -> `algorithms/` -> `genetic_algorithm/`. The `game/` package must not import Pygame, so it works headless.

---

## 12. Testing Plan

Write the rule tests **before** the AI.

| Test file | What it checks |
|---|---|
| `test_rules.py` | Pawn moves, edges, one action per turn, wall count, win detection, turn cap draw |
| `test_jump.py` | Straight jump, diagonal jump, edge behind opponent, both diagonals blocked |
| `test_wall_blocking.py` | Overlap, crossing, out of bounds, wall that blocks every path is rejected |
| `test_bfs.py` | Shortest path on empty board, with walls, unreachable goal |
| `test_apply_undo.py` | State (positions, walls, counts, current player, status, ply count) identical after apply then undo, over thousands of random moves |
| `test_state_hash.py` | Hash changes when any search-relevant field changes; returns to the original value after apply then undo; current player is part of the key |
| `test_move_generator.py` | **Complete generator** contains every legal pawn move and wall |
| `test_candidate_generator.py` | Every candidate move is legal; every legal pawn move is included; candidate walls are a subset of all legal walls; **quality benchmark** measures missed best moves against complete generation |
| `test_evaluation.py` | Sign rule, mirrored position gives the same score, terminal and draw scores, centrality direction (if used) |
| `test_search_perspective.py` | MAX/MIN follows `root_agent` and `current_player`; same agent as Player 1 and Player 2 behaves consistently |
| `test_equivalence.py` | AI 2 and AI 3 return the same minimax score on 200+ sampled positions over the same candidate tree |
| `test_timeout.py` | Returns a legal move from the last completed depth; never uses a partial iteration; **a forced timeout mid-search leaves the complete state (positions, walls, wall counts, current player, game status, ply count, hash) identical to the state before the search** |
| `test_transposition.py` (if implemented) | Cached and uncached search return equivalent scores |
| `test_ai.py` | Every agent always returns a legal move; games finish within the turn cap; same seed gives the same game |
| UI responsiveness check | The window stays responsive while the AI searches (manual or scripted check) |
| `test_repetition.py` | Third occurrence of a state with the same player to move ends the game as a draw; counter resets after a wall |
| `test_endgame.py` (if implemented) | Shortcut agrees with full search on sampled endgames; disagreement rate recorded |
| `test_tactical.py` | Every agent finds the expected move in the hand-made tactical positions (win in one, must-block, forced jump) |
| `test_serialization.py` | State to text and back gives an identical state and hash |
| `test_fuzz.py` | Thousands of random-playout games never crash, never reach an illegal state and always end |
| `test_differential.py` | The fast BFS and wall-legality code agree with a slow, obviously correct version on random positions |
| `test_ga.py` | Crossover and mutation keep weights in range, `w1` stays 1, `w2 >= 0.1`, resume from checkpoint continues correctly; **lexicographic ranking never lets path advantage overturn a higher win-score rate; the stable-ID tie-break is deterministic; tournament selection uses the 16-game key for every individual** |
| `test_stats.py` | Paired permutation test matches hand-computed p-values on small examples; Wilson and bootstrap intervals match reference values; the binomial test excludes draws and reports the draw count |
| `test_determinism.py` | Same seed gives identical results twice, also across worker processes (timings excluded) |
| `test_ann_features.py` (extension) | Mirrored position (players swapped, perspective swapped) gives identical features; left-right flipped board gives identical features; all features inside their stated ranges |
| `test_ann_network.py` (extension) | Numerical gradient check passes (relative error below 1e-5); loss decreases on a tiny synthetic set; same seed gives identical parameters; save then load gives identical outputs |
| `test_ann_dataset.py` (extension) | Train, validation and test sets share **no game id and no opening seed**; no position comes from a held-out evaluation seed; labels are in `[-1, 1]` and draws are 0 |
| `test_ann_evaluator.py` (extension) | Evaluator returns the same score for mirrored positions; terminal scores are unchanged; AI 5 with and without pruning gives equal scores (tolerance 1e-9); AI 5 always returns a legal move within the time limit |

Run all tests with `python -m unittest discover tests`.

---

## 13. User Interface Requirements

- Draw the 9x9 board, both pawns, placed walls and wall counts.
- Mouse: click a highlighted cell to move; hover between cells to **preview a wall**, click to place; keyboard shortcut to toggle wall orientation.
- **Highlight legal moves** including jumps.
- **Illegal-move feedback** (for example a red wall preview and a short message "this wall blocks the path").
- **"AI thinking..."** indicator, with the per-move time limit; the window stays responsive and user input is blocked while the AI searches (Section 10.2).
- **Game-over screen** with the winner, turn count and a Play Again button.
- **Menu:** Player vs Player, Player vs AI, difficulty (Easy/Medium/Hard), who moves first.

---

## 14. Build Order, Schedule and Milestones

Total: **7 weeks** (6 weeks of work plus a **buffer week**, because GA training often slips).

| Step | Work | Files | Time | Done when |
|---|---|---|---|---|
| 1 | Board, players, full rules (jumps, walls, apply/undo), state hash, repetition rule, serializer and ASCII printer | `board.py`, `state.py`, `player.py`, `rules.py`, `move.py`, `game_engine.py`, `tools/` | Week 1 | Rule, jump, apply/undo, hash and serialization tests pass |
| 2 | BFS and wall-blocking check | `bfs.py` | Week 1-2 | BFS and blocking tests pass |
| 3 | Playable Pygame game (human vs human) | `display.py`, `controls.py`, `menu.py`, `main.py` | Week 2 | A full manual game can be played and finished |
| 4 | Random AI and BFS AI (AI 1) | `random_agent.py`, `bfs_agent.py` | Week 3 | Both finish games within the turn cap |
| 5 | Evaluation, both move generators, Minimax (AI 2), Alpha-Beta (AI 3), iterative deepening, AI worker in the GUI | `evaluation.py`, `move_generator.py`, `search.py`, `ai_worker.py` | Week 3-4 | Perspective, generator and equivalence tests pass; node counts logged; UI stays responsive |
| 6 | Headless simulator, speed measurement, tactical positions, success criteria fixed, GA training with checkpoints (AI 4), random-search baseline | `simulate.py`, GA files, `random_search.py` | Week 4-5 | `weights.json` produced; GA log and checkpoints saved; criteria and hypotheses written down before experiments |
| 7 | Experiments, round robin, ablation, playtest, statistics, graphs | `compare.py`, `round_robin.py`, `ablation.py`, `results/` | Week 6 | CSVs and graphs for every required match-up |
| 8 | Report, slides, demo script, backup video, final testing | Report, slides, `docs/` | Week 6-7 | Report and demo ready; traceability table complete |
| Buffer | Fix slips, rerun GA if needed | | Week 7 | |

**Main advice:** finish a fully playable game first. Add the AI only after the rules are tested. This avoids debugging rules and algorithms at the same time.

### 14.1 Implementation priority

Do not implement every optimization at once. Apply the corrections in this order:

1. Game state and search-player perspective (`root_agent`).
2. Four-feature evaluation function.
3. Complete vs candidate move generators.
4. Correct GA fitness and population/fitness association.
5. Turn-cap outcome and experiment statistics.
6. Iterative-deepening timeout.
7. Responsive Pygame AI worker.
8. Transposition table, only after the basic search is correct (optional stretch goal in Week 5).
9. Expanded tests and reproducibility records.

First finish and test the rules, BFS and the basic playable game. Then implement Minimax, Alpha-Beta and the GA, in that order.

---

## 15. Risks and Mitigation

| Risk | How to handle |
|---|---|
| Search is too slow | Candidate walls, move ordering, caching, lower depth, time limit |
| Illegal wall or jump bugs | Write rule tests first, finish a manual game before AI |
| Undo bugs corrupt the state | `test_apply_undo.py` with random move sequences |
| Games repeat or never end | Seeded randomness, random openings, 200-ply cap |
| GA takes too long | Depth 2, fewer games per individual, multiprocessing, run overnight |
| GA overfits or shows no improvement | Opponent pool, fresh seeds, held-out validation; report honestly |
| Sign errors between Player 1 and 2 | Agent-perspective evaluation and the mirrored-position test |
| Schedule slip | Buffer week, weekly milestones |
| Candidate walls miss the best move | Measure the miss rate (Section 6.4); widen the candidate rule if needed |
| Cached search gives wrong scores | Make the transposition table optional; validate against the uncached search |
| UI freezes during search | Background worker or process, state snapshot, time limit |
| GA fitness values mixed across generations | Keep fitness tied to its individual and seed set; use a fixed selection seed set at the end |
| Pawn oscillation until the turn cap | Threefold repetition rule; report repetition draws |
| Results differ between runs | Seeded RNG objects, total move ordering, fixed `PYTHONHASHSEED` (Section 20.1) |
| Multiprocessing fails on Windows or macOS | Spawn-safe pattern (Section 20.2) |
| GA run crashes late | Checkpoint every generation and `--resume` |
| GA ranking is noise | Same seeds in a generation, top-6 re-evaluation, more games at the end |
| Plan is too big for the schedule | Must / Should / Could tiers (Section 19) |
| Live demo fails | Saved positions, spectator mode, recorded backup video (Section 22) |
| Timeout leaves the board in a child state | `try/finally` around every apply/undo and a state-restoration test |
| Generalization claimed from opponents used in training | Separate training, benchmark and held-out opponent lists (Section 7.7) |
| Wrong statistical test for paired games | Choose the test from the design (Section 9.4) |
| ANN extension distracts from unfinished Must items | Gate: start only after the gate conditions in Section 23.1 |
| ANN overfits or learns the training agents' habits | Split by game, held-out seeds and opponents, baselines, early stopping (Section 23.5) |
| ANN too slow inside search | Cost measurement, feature caching, small network (Section 23.6) |
| ANN does not beat the GA-tuned linear evaluation | Report it as a negative result; stop rule in Section 23.11 |

---

## 16. Report Outline

Numbered 1-9 with sub-sections `x.y`. Match the final numbering to your course template.

| No. | Section | Contents |
|---|---|---|
| 1 | Abstract | Quoridor, problem, algorithms, main results |
| 2 | Introduction | AI in games, Quoridor overview, problem definition, goals, scope |
| 3 | Theoretical Background | 3.1 BFS, 3.2 Minimax, 3.3 Alpha-Beta, 3.4 Genetic Algorithm, 3.5 Artificial Neural Network (extension) |
| 4 | Methodology and Implementation | 4.1 Game environment, 4.2 Rule implementation, 4.3 AI development, 4.4 Evaluation function, 4.5 Tools (Python, Pygame), 4.6 ANN design (extension) |
| 5 | Results and Analysis | 5.1 Experimental setup, 5.2 Performance evaluation, 5.3 Comparison of AI versions, 5.4 Discussion |
| 6 | Conclusion | Summary, how algorithms work together, objectives met |
| 7 | Future Work | Better search (transposition tables, killer-move and history heuristics, aspiration windows), Monte Carlo Tree Search as a comparison, phase-dependent weights, extra evaluation features, improved GA, online play, better GUI |
| 8 | References | AI textbook, research papers (BFS, Minimax, GA), Quoridor rules, **related Quoridor AI work you found and read** (cite it; do not copy code without checking its licence), Python and Pygame docs |
| 9 | Appendix | Source code, key snippets, screenshots, extra results, AI-assistance declaration (if your course requires it), reproducibility record |

**Results section checklist:** setup (seeds, games, hardware, reproducibility record), wins/draws/losses tables, the statistical test that matches each design with effect sizes and intervals, results split by opponent role (training, benchmark, held-out), turn-cap games reported separately, randomized-opening results (the normal-opening group, if run, labelled exploratory), graphs, depth study in plies, Alpha-Beta node and time reduction with the qualified wording (Section 6.7), candidate-generator miss rate, GA fitness curve, before/after GA comparison on held-out seeds, limitations.

---

## 17. Project Management

- Use **git** from day one. Commit after each passing test group; tag each milestone.
- Pin the **exact versions you actually installed and tested** in `requirements.txt` (check with `pip freeze`); do not leave placeholders such as `pygame==2.x`.
- Keep the reproducibility record from Section 9.7 in the results metadata and this project guide.
- Assign roles if working in a team: rules and engine, AI search, GA and experiments, UI, report.
- Keep install, play, test, training and experiment commands together in this consolidated project guide.
- Hold a short weekly check against the milestone table.
- Keep an **AI-assistance declaration** in `docs/` and the report appendix if your course requires one (see Section 21). Make sure every team member can explain every algorithm.
- Optional engineering extras (Could tier): continuous integration that runs the tests, a linter and type hints, move history with a simple notation, save and load games, undo for human players, colorblind-safe colours.

---

## 18. Final Checklist

- [ ] All rules implemented: start rows, first mover, walls, crossing, jumps, blocked jumps, turn-cap draw, repetition draw
- [ ] `GameState` defined; apply/undo, state-hash and serialization tests pass
- [ ] Rule, jump, blocking, BFS, generator, evaluation and perspective tests pass; fuzz and differential tests pass
- [ ] Complete and candidate move generators both exist, the candidate rule follows Section 6.2, and the miss rate is measured
- [ ] Tactical positions pass for every agent
- [ ] Manual game playable in Pygame with previews and feedback; UI stays responsive during AI search
- [ ] Random AI and AI 1 clearly defined and working
- [ ] AI 2 and AI 3 return identical scores (equivalence test)
- [ ] Iterative-deepening timeout returns a legal move from the last completed depth
- [ ] Randomized-opening experiments run (required); the normal-opening group, if run, is labelled exploratory
- [ ] Headless simulator works without Pygame; same seed gives the same results
- [ ] GA uses `w1 = 1` and three genes, lexicographic ranking, repair rule, training/refinement/selection/held-out seed sets, checkpoints; log saved
- [ ] Training opponents, benchmark opponents and held-out opponent types are listed separately and the held-out ones were never used in training or tuning
- [ ] Pseudo-code and prose agree on which fitness value is used for selection, elites, final choice and reporting
- [ ] A forced-timeout test confirms the state is unchanged after a timeout
- [ ] Random-search baseline run with the same budget
- [ ] `weights.json` loaded by AI 4
- [ ] Success criteria and hypotheses written down **before** the main experiments
- [ ] 50-100 games per match-up with swapped first player; paired seeds for key comparisons
- [ ] Wins, draws, losses reported; the test matches the design (paired permutation test for paired games; binomial test with draws excluded and counted for independent games); effect sizes and intervals reported
- [ ] Turn-cap and repetition games reported separately from goal wins; effective-wall fraction reported
- [ ] Round robin, ablation and playtest done (Should tier)
- [ ] CSV results, graphs and reproducibility metadata saved in `results/`
- [ ] Exact dependency versions pinned; run commands documented in the README
- [ ] Traceability table complete; report numbering checked against the course template
- [ ] AI-assistance declaration included if required
- [ ] Slides, demo script and backup video ready
- [ ] *(Extension, only if built)* ANN data split by game; baselines reported; AI 5 compared with AI 3 **and** AI 4 under the paired protocol; H5-H7 reported honestly; cost measured; ANN tests pass

---

## 19. Scope Tiers, Non-goals and Success Criteria

This plan is large. Use these tiers so you always know what to finish first and what to drop.

### 19.1 Must / Should / Could

| Tier | Items |
|---|---|
| **Must** (project fails without these) | Full rules with tests; BFS and wall-blocking check; playable Pygame game (PvP); Random AI and AI 1; evaluation (agent perspective, `root_agent` MAX/MIN); complete and candidate generators; AI 2 and AI 3 with the equivalence test; headless simulator with seeded determinism; GA with three genes and the exact fitness; match-ups of 50-100 games with swapped first player (randomized openings); wins/draws/losses and confidence intervals; turn-cap and repetition draws; report, README and run commands |
| **Should** (strong project) | Iterative-deepening timeout and the responsive AI worker; candidate-quality experiment; random-search baseline; held-out opponent variants; training/refinement/selection/held-out seed sets; paired design and permutation test for H1; GA checkpoints; tactical positions; round robin; ablation; human playtest; bootstrap interval; success criteria and traceability table; recorded backup demo video |
| **Could** (only with spare time) | Transposition table; centrality feature; independent GA runs, sensitivity and depth transfer; normal-opening experiment group (exploratory); endgame shortcut; Zobrist hashing; spectator-mode polish; MCTS comparison; CI, linting, type hints; save/load, undo, notation |
| **Extension** (only after the Must and Should items are verified) | ANN evaluation function (AI 5): Section 23 |

If time runs short, cut from the bottom of the Could tier upward. Never cut a Must item.

### 19.2 Non-goals

- Four-player Quoridor, online multiplayer, mobile version.
- Deep reinforcement learning (AlphaZero-style self-play with large networks), convolutional networks, GPUs and deep-learning frameworks. A **small NumPy ANN evaluator** is allowed as the optional extension in Section 23.
- Tournament-strength play. The goal is to compare the four course algorithms honestly, not to build the strongest possible agent.
- Changing the official rules, apart from the two documented simulation rules (turn cap and repetition draw).

### 19.3 Success criteria and planned hypotheses

Write the team's final thresholds into `docs/` **before running the main experiments** (Week 5). Suggested starting values:

| Criterion | Suggested threshold |
|---|---|
| Rules and engine | All rule tests pass; 1,000 random-playout games finish with no illegal state |
| Baseline sanity | AI 1 beats Random with win-score rate of at least 90% |
| Alpha-Beta correctness | AI 2 and AI 3 give the same score on 100% of sampled positions |
| Alpha-Beta benefit | Report the node and time reduction at depth 3 (target: a clear reduction; state the actual value) |
| Speed | Under about 1 second per move at depth 2 with the default `K` |
| Strength ordering | AI 3 beats AI 1 with win-score rate above 50% |

**Planned (primary) hypotheses** (all evaluated in the randomized-opening group)

- **H1:** AI 4 (GA weights) has a win-score rate above 50% against AI 3 (default weights) on the **held-out seeds**. This tests unseen seeds against a known opponent. Analysis: paired permutation test (Section 9.4).
- **H2:** AI 3 returns the same score as AI 2 while exploring fewer nodes.
- **H3:** AI 3 beats AI 1.
- **H4:** AI 4 scores at least as well as AI 3 (default weights) against the **held-out opponent types** (Random AI, Wall-Rusher, AI 3 Alt-Weights). This is the generalization claim. Analysis: paired comparison under matched seeds and sides.

- **H5 (only if the ANN extension is built):** AI 5 (ANN evaluation) has a win-score rate above 50% against AI 3 (default weights) on the **held-out seeds**. Analysis: paired permutation test.
- **H6 (exploratory, two-sided):** AI 5 and AI 4 (GA-tuned linear weights) differ in win-score rate. This is the real question of the extension: does a learned evaluation beat a tuned linear one?
- **H7 (exploratory):** on the held-out test games, the ANN's sign accuracy is higher than a linear-regression baseline on the same 13 features.

Everything else (depth transfer, ablation, round robin, sensitivity, **normal-opening results**) is **exploratory** and labelled that way. If H1 or H4 fails, report it honestly: the objective is to *compare* with and without the GA, so a negative result still meets the objective.

---

## 20. Engineering Notes

### 20.1 Reproducibility traps in Python

- Create one `random.Random(seed)` object per agent and per game. **Never use the global `random` module** in agents, the simulator or the GA.
- Do not rely on `set` or `dict` iteration order. Give moves a **total order** (score, type, row, column, orientation) and sort before searching.
- Set the environment variable `PYTHONHASHSEED=0` for experiment and training runs, and record it in the metadata.
- Derive each worker's seed from the master seed and the game or individual index (for example `master * 1_000_003 + index`). Never share one RNG across processes.
- Compare floating-point scores with a small tolerance (`abs(a - b) < 1e-9`) in the equivalence test.
- Time-limited play is **not** deterministic. Experiments use fixed depth and no time limit.
- `test_determinism.py` runs the same seeded experiment twice and compares every column except timings.

### 20.2 Multiprocessing that works on every operating system

Windows and macOS start workers with `spawn`, which re-imports your modules. Rules:

- Put all entry-point code under `if __name__ == "__main__":`.
- Use `multiprocessing.get_context("spawn")` explicitly so Linux behaves the same.
- Send only plain, picklable data to workers (weight lists, integer seeds, config values). **No lambdas**, no open files, no Pygame objects.
- Build agents and states **inside** the worker function.
- Use at most `cores - 1` workers. Do not import Pygame in worker modules.
- A spawn-safe example is in Appendix A.6.

### 20.3 Performance budget

- With a branching factor `b` (candidate walls capped by `K` plus pawn moves, about 20) the leaf counts without pruning are roughly `b^d`: about 400 at depth 2 and 8,000 at depth 3. Alpha-Beta with good ordering cuts this substantially.
- Each leaf needs the evaluation (two BFS runs on 81 cells) and each wall candidate needs legality checks. **Measure the real cost in Week 4** and update this budget. The figures above are estimates, not measurements.
- Target: about 1 second per move at depth 2 and a few seconds at depth 3. If you miss the target, lower `K`, lower the depth, add caching, or optimize BFS, in that order.
- **Benchmark positions:** sample 50 positions from self-play games (for example AI 1 vs Random) at plies 10, 30 and 60, with fixed seeds, and store them in `data/benchmark_positions.json`. Use the same set for the node comparison and the candidate-quality experiment.

### 20.4 Experiment resource plan

Total compute is `games x seconds per game / cores`. Fill in the table after measuring in Week 4. The example assumes **2 seconds per game at depth 2** (an assumption to replace with your measurement).

| Item | Games (example) | Hours at 2 s/game, 1 core |
|---|---|---|
| 7 main match-ups x 100 games, randomized openings (double if the optional normal group is run) | 700 (1,400) | about 0.4 (0.8) |
| Held-out opponent variants (3 x 100) | 300 | about 0.2 |
| Round robin (10 pairs x 100) | 1,000 | about 0.6 |
| One GA run (7,680 training + 5,760 refinement + about 2,100 final selection) | about 15,500 | about 8.6 |
| Random-search baseline (same total games) | about 15,500 | about 8.6 |
| 3-5 extra GA runs (Could) | 46,500-77,500 | 26-43 |
| Depth-3 experiments | measure; can be 10x slower per game | measure |

Divide by the number of cores you use. Decide where results are stored (`results/`) and who runs which job.

### 20.5 Run commands

The current verified commands are listed in Section 27.2; use the option names supported by the current CLI:

```
python main.py                                             # play the game
python -m unittest discover tests                          # all tests
python -m genetic_algorithm.train --seed 366 --run-id r1   # train (add --resume to continue)
python -m genetic_algorithm.random_search --seed 366       # baseline
python -m experiments.simulate --match ai4:ai3 --games 100 --openings randomized --depth 2
python -m experiments.round_robin --games 100 --depth 2
python -m experiments.candidate_quality
python -m experiments.compare --results results/           # tables, intervals, graphs
```

### 20.6 Debugging and testing tools

- **State serializer** (`tools/serialize.py`): state to compact text and back. Paste a bug position into a test or a chat message.
- **ASCII board printer** (`tools/ascii_board.py`): show pawns, walls and counts in the terminal.
- **Fuzz test:** thousands of random-playout games that must never crash or reach an illegal state.
- **Differential test:** compare the fast BFS and wall-legality code with a slow, obviously correct version on random positions.
- **Tactical positions** (Section 9.8) double as regression tests.

---

## 21. Course Alignment and Traceability

### 21.1 Objective traceability table

| Objective | Implemented by | Evidence (experiment or test) | Report section |
|---|---|---|---|
| 1. Board and rules | `game/`, rules | Rule, jump, blocking, apply/undo, fuzz tests | 4.1, 4.2 |
| 2. BFS | `bfs.py` | BFS and differential tests, wall-blocking tests | 3.1, 4.2 |
| 3. Minimax | `search.py`, AI 2 | Perspective test, depth study, tactical positions | 3.2, 5.2, 5.3 |
| 4. Alpha-Beta | `search.py` flag, AI 3 | Equivalence test, node and time comparison | 3.3, 5.3 |
| 5. Genetic Algorithm | `genetic_algorithm/`, AI 4 | GA log, held-out validation, random-search baseline | 3.4, 5.3, 5.4 |
| 6. Compare with and without optimization | `experiments/` | Match-ups, round robin, ablation, hypotheses H1-H3 | 5.3, 5.4 |
| 7. (Extension) Learned evaluation with an ANN | `ann/`, AI 5 | ANN quality metrics, AI 5 match-ups, H5-H7 | 3.5, 4.6, 5.x |

Keep a copy of this table in `docs/` and fill in the evidence column as you go.

### 21.2 Course template check

- I could not see `ProjectReportTemplate.pdf`. **Compare the section numbering and required headings in Section 16 with the template** and adjust Section 16 to match. The earlier outline used 4.x numbering inside a 4-part structure, which may be what your template expects.
- Check the required length, font, citation style and submission format against your course instructions.
- Check whether the course asks for a presentation, a demo, a peer evaluation or a code submission and follow its rules.

### 21.3 AI-assistance declaration

The early outlines for this project were produced with an AI assistant. Check your course's policy. If a declaration is required (or even if it is only advisable), write a short statement in `docs/` and the report appendix saying which parts (planning, outline, review) were AI-assisted. Make sure every team member can explain and defend all code and algorithms in their own words.

### 21.4 Related work and citations

Search for existing Quoridor AI work (for example minimax-based and Monte Carlo agents) and read it. Cite what you use, say how your approach differs, and do not copy code without checking its licence. I have not verified any specific references for you, so find and check them yourself.

---

## 22. Presentation and Demo Plan

**Slide outline (about 10-12 slides):** title and team; the problem (Quoridor, rules in one slide); system architecture; BFS and wall legality; evaluation function; Minimax and Alpha-Beta (with the node-reduction chart); the Genetic Algorithm (fitness, loop, curve); experiment design; results (win rates with intervals, round robin); limitations and honest findings; conclusion and Future Work; live demo.

**Demo script (about 3 minutes):**

1. Start a Player vs AI game on Medium; place a wall and show the illegal-wall feedback.
2. Show the "AI thinking..." indicator staying responsive.
3. Switch to AI vs AI spectator mode (AI 3 vs AI 4) with a node counter on screen.
4. Load a saved tactical position and show the AI finding the right move.

**Safety nets:** keep saved positions to load instantly, a spectator mode that needs no human input, and a **recorded backup video** of the demo in case the live demo fails.

**Likely questions to prepare:** why BFS ignores the opponent pawn; why Alpha-Beta gives the same result as Minimax; what the candidate generator loses; whether the GA overfits; why the turn cap and repetition rule exist; what you would do with more time.

---

## 23. ANN Extension (AI 5)

### 23.1 Purpose, scope and gate

This extension adds an **artificial neural network (ANN)** as a learned evaluation function. The search is unchanged. It answers one question: *does a small learned evaluation beat the hand-built linear one, with or without GA tuning?*

**Gate: start the extension only when all of these are true.**

1. The results tables are regenerated from agent-perspective summaries and audited (`tools/audit_results.py`).
2. A playable human vs AI mode exists.
3. The Alpha-Beta node and speed measurements and the paired H1 and H3 results are in the report.
4. The scope tiers in Section 19 show every Must item done.

If any gate condition is open, finish it first. The ANN adds results to the report; it does not repair missing ones.

**Non-goals:** deep reinforcement learning, convolutional networks, GPU training, PyTorch or TensorFlow, and Monte Carlo Tree Search. Use **NumPy only**, so the project stays portable and every step can be explained.

### 23.2 Design choices and why

- **Learned evaluator inside the same search.** AI 5 uses the same Minimax, Alpha-Beta, candidate generator, ordering and depth as AI 3 and AI 4 (Section 5.9). Only the evaluator differs, so the comparison is fair and the equivalence tests still apply.
- **Hand-built features, not raw board cells.** A raw encoding needs far more data and compute than a Python project can afford. The 13 features reuse BFS distances and wall counts you already compute, and they are easy to explain.
- **Small network.** 13 inputs, hidden layers of 16 and 8, one output: **369 parameters**. A forward pass is a few tiny matrix products.
- **Supervised learning from self-play outcomes, not GA neuroevolution.** 369 genes with a population of 24 and 16 noisy games per individual would not give a usable signal. Neuroevolution is listed only as a Could fine-tuning step (Section 23.7).

### 23.3 Network and features

All features are computed **from the agent's perspective** (the same rule as Section 5.2) and scaled to roughly `[-1, 1]` or `[0, 1]`:

| # | Feature | Scaling |
|---|---|---|
| 1 | `D_AI`, agent's shortest-path length | divide by 20, cap at 1 |
| 2 | `D_opp` | divide by 20, cap at 1 |
| 3 | `D_opp - D_AI` | divide by 10, clip to `[-1, 1]` |
| 4 | `W_AI`, agent's walls left | divide by 10 |
| 5 | `W_opp` | divide by 10 |
| 6 | Agent's progress toward its goal row | rows travelled divided by 8 |
| 7 | Opponent's progress toward its goal row | rows travelled divided by 8 |
| 8 | Agent's column distance from the center | `abs(col - 4) / 4` |
| 9 | Opponent's column distance from the center | `abs(col - 4) / 4` |
| 10 | Pawns adjacent | 0 or 1 |
| 11 | Agent's number of legal pawn moves | divide by 5 |
| 12 | Opponent's number of legal pawn moves | divide by 5 |
| 13 | Agent to move | 0 or 1 (tempo matters in a race) |

Features 8 and 9 are symmetric under a left-right flip, so no flip augmentation is needed (test it anyway).

**Architecture:** `13 -> 16 (tanh) -> 8 (tanh) -> 1 (tanh)`. The output `v` lies in `(-1, 1)` and the search score is `SCALE * v` with `SCALE = 20`, so non-terminal scores stay far below the terminal scores `+/-(WIN_SCORE + depth)`. Terminal and draw handling are unchanged.

**Training settings (suggested defaults):** Xavier initialization, MSE loss with L2 weight decay `1e-4`, Adam with learning rate `1e-3`, mini-batches of 64, at most 200 epochs, early stopping on validation loss (patience 15), fixed seed. A tested NumPy implementation is in Appendix A.10.

### 23.4 Data generation and labels

**Games.** Generate self-play games with the headless simulator between **training-pool agents only** (AI 1, AI 3 default, AI 4), at depth 2, with randomized openings. Add exploration: with probability 0.1 per move, an agent plays a random legal pawn move, to widen the set of positions. **Never use held-out opponent types** (Section 7.7) to generate data.

**Samples.** For every non-terminal position in a game, store the feature vector from **both** players' perspectives, each with its own label.

**Labels (primary: game outcome).** Let `z` be the final result from that perspective: win `+1`, draw `0`, loss `-1` (turn-cap and repetition draws count as 0). Use the discounted label `y = z * 0.98^k`, where `k` is the number of plies from the position to the end of the game. Discounting makes positions near a decided end more extreme than early ones.

**Optional teacher blend (Could).** `y' = 0.5 * y + 0.5 * tanh(S / 20)` where `S` is AI 4's depth-3 search score from that perspective. This is search distillation; it costs extra compute and mixes the teacher's biases into the label, so label it clearly if used.

**Size.** About 2,000 games at roughly 60 plies and two perspectives gives about 240,000 samples. At 2 s per game this is about 1.1 hours on one core. Measure the real time first.

**Splitting (leakage control).** Positions from the same game are strongly correlated, so **split by game id**: 70% train, 15% validation, 15% test, with disjoint opening seeds. The NN data seeds are separate from the GA training, refinement, selection and held-out evaluation seeds (Section 8.3). `test_ann_dataset.py` enforces this.

### 23.5 Training, baselines and metrics

Report on the **test split**, and never tune on it:

- **MSE** and **sign accuracy** (does the sign of `v` match the sign of `z` for decisive games).
- **Baselines the ANN must beat:** (a) always predicting the training-set mean label; (b) **linear regression on the same 13 features** (this is the fair "linear evaluation" comparison and the reference for H7); (c) the existing linear evaluator's score squashed with `tanh(E / 20)`, as a correlation check.
- **Calibration:** mean label by decile of predicted value.
- Learning curve (Could): validation loss for 500, 1,000 and 2,000 games.
- Save `ann_weights.npz` and `ann_meta.json` (architecture, feature list, `SCALE`, seeds, dataset hash, split lists, git commit).

### 23.6 Integration (AI 5)

- `ANNEvaluator.evaluate(state, root_agent)` builds the 13 features from `root_agent`'s perspective, runs the forward pass in `float64` and returns `SCALE * v`. Terminal states are handled before it is called.
- **Same everything else:** candidate generator, ordering, depth, `K`, time limit, tie-breaking and seeds as AI 3 and AI 4.
- **Cost.** The BFS-based features dominate. Measure milliseconds per evaluation, per move and per game for AI 4 and AI 5 at depths 1-3 (Section 23.8, E3). Target: AI 5 no more than about twice as slow as AI 4. If it is slower, cache features by state hash, share the two BFS results with the move-ordering code, and keep the network small.
- **Determinism.** Set `OMP_NUM_THREADS=1` and `MKL_NUM_THREADS=1` for experiment runs so BLAS threading cannot change float summation order; record this in the metadata (Section 9.7).
- AI 5 enters the difficulty menu (Section 7.6) **only if** it beats AI 4 in the paired experiment.

### 23.7 Optional: GA fine-tuning (Could)

Start the GA population around the supervised weights (small Gaussian noise) and evolve all 369 parameters with the existing machinery. Expect weak, noisy gains at this budget; evaluate with the same paired protocol and report a negative result if there is no improvement. This reuses the GA but is **not** a replacement for supervised training.

### 23.8 Experiments

| ID | Experiment | Design | Tier |
|---|---|---|---|
| E1 | **Model quality** | Test-split MSE and sign accuracy for the ANN and the three baselines (Section 23.5) | Extension |
| E2 | **Strength** | AI 5 vs AI 3 default (H5), AI 5 vs AI 4 (H6), AI 5 vs AI 1, vs Random, and vs each held-out opponent type. Paired design, 50 pairs, randomized openings, held-out seeds, agent-perspective scores, paired permutation tests (Section 9.4) | Extension |
| E3 | **Cost** | Nodes, ms per evaluation, seconds per move for AI 4 and AI 5 at depths 1, 2, 3 on the 50 benchmark positions | Extension |
| E4 | **Failure analysis** | Tactical-suite pass rate for AI 5; positions where AI 4 and AI 5 choose different moves | Extension |
| E5 | **Ablations** | Remove one feature group and retrain; hidden size 4, 8, 16, 32; data size curve | Could |
| E6 | **Distribution shift** | Generate extra data from AI 5's own games, retrain once, test again | Could |

Both AI 4 and AI 5 were trained using the same training-pool opponents, so "seen opponent" results are comparable. The held-out opponent types give the generalization comparison.

### 23.9 Risks and how to handle them

| Risk | Handling |
|---|---|
| Positions in the training data differ from positions AI 5 reaches in play (distribution shift) | Held-out evaluation; optional second data round (E6) |
| Noisy outcome labels (a good position can still lose) | Discounting; optional teacher blend; report validation metrics honestly |
| Leakage between train and test | Split by game and opening seed; `test_ann_dataset.py` |
| Python speed | Small network, feature caching, cost experiment E3 |
| Overclaiming | Call it a "small multilayer perceptron evaluator", not "deep learning". Say the network is small and the data is self-play from fixed agents |
| ANN does not beat the baselines | Report it as a result; the stop rule below applies |

### 23.10 Files and commands

`ann/features.py`, `ann/network.py`, `ann/dataset.py`, `ann/train_ann.py`, `ann/evaluator.py`, `agents/ann_agent.py`, `experiments/ann_compare.py`, `ann_weights.npz`, `ann_meta.json`, and the four ANN test files (Section 11). Commands (adjust option names to your code):

```
python -m ann.dataset --games 2000 --seed 4242            # generate and split data
python -m ann.train_ann --seed 366                        # train, print baselines, save weights
python -m experiments.ann_compare --pairs 50 --depth 2    # E2 and E3
```

### 23.11 Schedule and stop rule

About three weeks after the gate is passed:

- **Week A:** features, network, gradient check and tests; data generation.
- **Week B:** training, baselines, `ANNEvaluator`, integration tests (mirror, pruning equivalence, legal moves, time limit).
- **Week C:** experiments E1-E4, report sections 3.5, 4.6 and 5.x.

**Stop rule.** If at the end of Week B the ANN does not beat the constant and the linear-regression baselines on the **validation** split, stop, report the negative result and spend the remaining time on the Must and Should items.

### 23.12 What to write in the report

- **3.5 Theory:** neuron, MLP, tanh, MSE, backpropagation, gradient descent and Adam, overfitting and validation.
- **4.6 Design:** the 13 features, architecture, labels, splits, integration (Sections 23.3-23.6).
- **5.x Results:** E1-E4, H5-H7 with the correct paired tests and intervals, and an honest limitations paragraph (small network, self-play from fixed agents, outcome-label noise).
- **Future work:** deeper networks, learning from AI 5's own games (reinforcement learning), larger feature sets or raw board encodings, PyTorch.

---

## 24. Appendix A: Pseudo-code

### A.1 Minimax with optional Alpha-Beta

```python
def search(state, depth, alpha, beta, root_agent, use_ab, stats, deadline=None):
    stats.nodes += 1
    if deadline is not None and now() > deadline:
        raise SearchTimeout
    if state.is_terminal():
        return terminal_score(state, root_agent, depth)   # +/-(WIN_SCORE + depth) or 0 for a draw
    if depth == 0:
        return evaluate(state, root_agent)                # always root agent's perspective

    maximizing = (state.current_player == root_agent)
    moves = ordered_moves(state)         # same generator and ordering for AI 2 and AI 3
    if maximizing:
        best = -INF
        for m in moves:
            state.apply(m)
            try:
                score = search(state, depth-1, alpha, beta, root_agent, use_ab, stats, deadline)
            finally:
                state.undo(m)            # always restore, even if SearchTimeout is raised
            best = max(best, score)      # alpha/beta and pruning only after a successful return
            alpha = max(alpha, best)
            if use_ab and alpha >= beta:
                break
        return best
    else:
        best = INF
        for m in moves:
            state.apply(m)
            try:
                score = search(state, depth-1, alpha, beta, root_agent, use_ab, stats, deadline)
            finally:
                state.undo(m)
            best = min(best, score)
            beta = min(beta, best)
            if use_ab and alpha >= beta:
                break
        return best
```

Do not catch and suppress `SearchTimeout` inside `search()`. Let it propagate after the `finally` block has restored the state. Use the same `try/finally` pattern in the root search of each iterative-deepening iteration. At the root, collect all moves with the best score and choose one with the seeded RNG. `depth` counts plies.

### A.2 Wall legality

```python
def wall_is_legal(state, wall):
    if state.walls_left(state.current) == 0: return False
    if out_of_bounds(wall) or overlaps(state, wall) or crosses(state, wall): return False
    state.apply(wall)
    ok = bfs_has_path(state, state.p1, goal_p1) and bfs_has_path(state, state.p2, goal_p2)
    state.undo(wall)
    return ok
```

### A.3 GA training loop (corrected)

```python
# Genes are [w2, w3, w4]; w1 is fixed at 1.0. repair() clamps to [0, 10] and enforces w2 >= 0.1.
# key(result) = (win_score_rate, mean_path_adv, -individual.id)   # lexicographic, higher is better
# TRAIN_OPPONENTS = [ai1, ai3_default]; held-out opponent types are NOT used anywhere in this loop.
start_gen, population, hall_of_fame = load_checkpoint_or_init(run_id)     # supports --resume

for gen in range(start_gen, GENERATIONS):
    train_seeds  = train_seeds_for_generation(run_seed, gen)      # 16 games per individual
    refine_seeds = refine_seeds_for_generation(run_seed, gen)     # 48 independent games, disjoint from train_seeds

    # (1) Initial evaluation: 16-game key for every individual.
    key16 = evaluate_population(population, TRAIN_OPPONENTS, train_seeds, games=16)
    log_generation(gen, population, key16, train_seeds)

    # (2) Elites: top 6 by key16 are re-evaluated on independent games and compared only among themselves.
    top = top_indices(key16, 6)
    key48 = {i: evaluate_individual(population[i], TRAIN_OPPONENTS, refine_seeds, games=48) for i in top}
    elite_idx = sorted(top, key=lambda i: key48[i], reverse=True)[:2]
    hall_of_fame.append(population[elite_idx[0]].copy())          # tied to its own generation

    save_checkpoint(run_id, gen, population, key16, hall_of_fame, rng_state)
    if gen == GENERATIONS - 1 or no_improvement_for(5):
        break

    # (3) Parent selection: tournament uses key16 for EVERY individual (same conditions for all).
    elites = [population[i].copy() for i in elite_idx]
    children = create_children(population, key16, count=22)       # tournament, blend crossover, mutation, repair
    population = elites + children                                # new individuals: fitness NOT yet known

# (4) Final choice: all candidates play the SAME fixed selection seeds.
candidates = unique(hall_of_fame + population)
key_sel = evaluate_population(candidates, TRAIN_OPPONENTS, SELECTION_SEEDS, games=48)
best_i = max(range(len(candidates)), key=lambda i: key_sel[i])
best, best_key = candidates[best_i], key_sel[best_i]
save_weights("weights.json", best, best_key, SELECTION_SEEDS)

# (5) Final report on held-out seeds (never used for training, refinement or selection).
report_seen   = evaluate_on_heldout(best, BENCHMARK_OPPONENTS, HELDOUT_SEEDS)        # unseen seeds, known opponents
report_unseen = evaluate_on_heldout(best, HELDOUT_OPPONENT_TYPES, HELDOUT_SEEDS)     # unseen opponent types
```

The key rule: every fitness value stays associated with the exact individual and evaluation conditions that produced it. The 48-game refinement is used only to choose elites and each generation's best. Adapt function names to your implementation.

### A.4 Wilson 95% confidence interval

```python
def wilson(wins, n, z=1.96):
    p = wins / n
    denom = 1 + z*z/n
    centre = (p + z*z/(2*n)) / denom
    half = z * ((p*(1-p)/n + z*z/(4*n*n)) ** 0.5) / denom
    return centre - half, centre + half
```

Use this for the win rate among **decisive** games: `wilson(wins, wins + losses)`.

### A.5 Bootstrap 95% interval for the win-score rate

```python
import random

def bootstrap_ci(scores, reps=10000, seed=366):
    # scores: one value per game: 1 (win), 0.5 (draw), 0 (loss)
    rng = random.Random(seed)
    n = len(scores)
    means = sorted(sum(rng.choice(scores) for _ in range(n)) / n for _ in range(reps))
    return means[int(0.025 * reps)], means[int(0.975 * reps)]
```

### A.6 Seeded, spawn-safe parallel evaluation

```python
import multiprocessing as mp
import random

def play_one(args):
    weights, opponent_name, seed, first_player = args      # plain, picklable data only
    rng = random.Random(seed)                               # per-game RNG, never the global one
    agent = make_agent("ai4", weights, rng)                 # build objects INSIDE the worker
    opponent = make_agent(opponent_name, None, rng)
    return run_game(agent, opponent, first_player, rng)     # returns a plain result record

def evaluate_individual_parallel(weights, opponents, seeds, workers):
    jobs = [(weights, opp, s, i % 2) for i, (opp, s) in enumerate(product(opponents, seeds))]
    ctx = mp.get_context("spawn")
    with ctx.Pool(workers) as pool:
        return pool.map(play_one, jobs)

if __name__ == "__main__":                                  # required for spawn on Windows and macOS
    main()
```

### A.7 Equal-budget random-search baseline

```python
rng = random.Random(search_seed)
n_candidates = GA_TOTAL_GAMES // GA_SELECTION_GAMES            # same total game budget as one GA run
candidates = [repair([rng.uniform(0, 10) for _ in range(3)]) for _ in range(n_candidates)]
keys = evaluate_population(candidates, TRAIN_OPPONENTS, SELECTION_SEEDS, games=GA_SELECTION_GAMES)   # same key, same opponents
best = candidates[argmax(keys)]
report_seen   = evaluate_on_heldout(best, BENCHMARK_OPPONENTS, HELDOUT_SEEDS)        # compare with the GA result
report_unseen = evaluate_on_heldout(best, HELDOUT_OPPONENT_TYPES, HELDOUT_SEEDS)
```

### A.8 Endgame race shortcut (heuristic)

```python
def endgame_score(state, root_agent):
    if state.walls_left(P1) == 0 and state.walls_left(P2) == 0:
        d_mover = bfs_distance(state, state.current_player)
        d_other = bfs_distance(state, other(state.current_player))
        mover_wins = d_mover <= d_other            # ignores pawn blocking and jumps
        winner_is_root = (mover_wins == (state.current_player == root_agent))
        return WIN_SCORE if winner_is_root else -WIN_SCORE
    return None                                     # not an endgame: keep searching
```

### A.9 Paired permutation (sign-flip) test

```python
import itertools
import random

def paired_permutation_test(diffs, reps=100_000, seed=366):
    # diffs: one value per matched pair: score_A(game1) + score_A(game2) - 1, each in [-1, 1].
    # Null hypothesis: the two agents are equal, so each difference is symmetric around 0.
    n = len(diffs)
    observed = abs(sum(diffs)) / n
    if n <= 16:                                     # exact test: all 2^n sign patterns
        count = total = 0
        for signs in itertools.product((1, -1), repeat=n):
            total += 1
            if abs(sum(s * d for s, d in zip(signs, diffs))) / n >= observed - 1e-12:
                count += 1
        return count / total                        # two-sided p-value
    rng = random.Random(seed)                       # Monte Carlo with a seeded RNG
    count = 0
    for _ in range(reps):
        if abs(sum(d if rng.random() < 0.5 else -d for d in diffs)) / n >= observed - 1e-12:
            count += 1
    return (count + 1) / (reps + 1)
```

Report the mean pair difference as the effect size, with a bootstrap 95% interval that resamples the **pairs** (not the individual games), and report the number of pairs won, tied and lost.

### A.10 NumPy MLP for the ANN extension (tested)

This class was run with a numerical gradient check (maximum relative error about 3e-9), a loss-decrease test and a determinism test. It has 369 parameters for sizes `(13, 16, 8, 1)`.

```python
import numpy as np

class MLP:
    """13 -> 16 -> 8 -> 1, tanh everywhere, trained with MSE and Adam. NumPy only."""
    def __init__(self, sizes=(13, 16, 8, 1), seed=366):
        rng = np.random.default_rng(seed)
        self.W, self.b = [], []
        for n_in, n_out in zip(sizes[:-1], sizes[1:]):
            limit = np.sqrt(6.0 / (n_in + n_out))                  # Xavier uniform
            self.W.append(rng.uniform(-limit, limit, (n_in, n_out)))
            self.b.append(np.zeros(n_out))
        self.m = [np.zeros_like(p) for p in self.params()]
        self.v = [np.zeros_like(p) for p in self.params()]
        self.t = 0

    def params(self):
        return [p for pair in zip(self.W, self.b) for p in pair]

    def forward(self, X):
        acts = [X]
        for W, b in zip(self.W, self.b):
            acts.append(np.tanh(acts[-1] @ W + b))
        return acts[-1][:, 0], acts                                  # value in (-1, 1), cache

    def loss_and_grads(self, X, y, l2=1e-4):
        v, acts = self.forward(X)
        n = len(y)
        loss = np.mean((v - y) ** 2) + l2 * sum(np.sum(W * W) for W in self.W)
        delta = (2.0 / n) * (v - y)[:, None] * (1 - acts[-1] ** 2)   # dLoss/d(pre-activation) of output layer
        gW, gb = [None] * len(self.W), [None] * len(self.W)
        for i in reversed(range(len(self.W))):
            gW[i] = acts[i].T @ delta + 2 * l2 * self.W[i]
            gb[i] = delta.sum(axis=0)
            if i > 0:
                delta = (delta @ self.W[i].T) * (1 - acts[i] ** 2)
        return loss, [g for pair in zip(gW, gb) for g in pair]

    def adam_step(self, grads, lr=1e-3, b1=0.9, b2=0.999, eps=1e-8):
        self.t += 1
        for p, g, m, v in zip(self.params(), grads, self.m, self.v):
            m *= b1; m += (1 - b1) * g
            v *= b2; v += (1 - b2) * g * g
            p -= lr * (m / (1 - b1 ** self.t)) / (np.sqrt(v / (1 - b2 ** self.t)) + eps)   # in-place update

    def n_params(self):
        return sum(p.size for p in self.params())
```

Training loop sketch:

```python
net = MLP(seed=MASTER_SEED)
best_val, patience = float("inf"), 0
for epoch in range(200):
    for xb, yb in minibatches(X_train, y_train, 64, rng):     # shuffled each epoch
        loss, grads = net.loss_and_grads(xb, yb, l2=1e-4)
        net.adam_step(grads, lr=1e-3)
    val = np.mean((net.forward(X_val)[0] - y_val) ** 2)
    if val < best_val - 1e-6:
        best_val, patience = val, 0
        best_params = [p.copy() for p in net.params()]
    else:
        patience += 1
        if patience >= 15:
            break                                             # early stopping
restore(net, best_params)
```

---

## 25. Appendix B: Config and File Formats

### B.1 `config.py` defaults

```python
BOARD_SIZE = 9
WALLS_PER_PLAYER = 10
MAX_PLIES = 200                  # reaching the cap = draw, end_reason "turn_cap"
REPETITION_LIMIT = 3             # same state, same player to move -> draw, end_reason "repetition"
DEFAULT_DEPTH = 2                # depth is counted in plies
MAX_DEPTH = 3
HUMAN_MOVE_TIME_LIMIT = 2.0      # seconds, iterative deepening (not used in experiments)
RANDOM_OPENING_PLIES = 4         # randomized-opening group only
DEFAULT_WEIGHTS = [1.0, 1.0, 0.3, 0.3]     # w1..w4, w1 fixed at 1
GA_FIXED_W1 = 1.0
GA_MIN_W2 = 0.1
WIN_SCORE = 1_000_000
USE_CANDIDATE_MOVES = True
K_CANDIDATE_WALLS = 16
MASTER_SEED = 366
PYTHONHASHSEED = 0               # set in the environment for experiments
FITNESS_PATH_CLIP = 10               # path advantage is a tie-breaker only (lexicographic ranking)
GA_GAMES_PER_INDIVIDUAL = 16
GA_REFINE_TOP = 6
GA_REFINE_GAMES = 48
GA_SELECTION_GAMES = 48
GA_TOTAL_GAMES = 15_500          # budget of one GA run; also the random-search budget
```

### B.2 `weights.json`

```json
{
  "weights": [1.0, 1.6, 0.4, 0.2],
  "fixed_w1": 1.0,
  "depth_plies": 2,
  "run_id": "r1",
  "selection_fitness": 0.71,
  "ranking": "lexicographic: (win_score_rate, mean(clip(D_opp - D_AI, -10, 10) / 10), -id)",
  "training_opponents": ["ai1", "ai3_default"],
  "heldout_opponent_types": ["random", "wall_rusher", "ai3_alt_weights"],
  "training_seeds": "train_seeds_for_generation(run_seed, gen) from master seed 366",
  "refinement_seeds": "refine_seeds_for_generation(run_seed, gen)",
  "selection_seeds": "SELECTION_SEEDS",
  "heldout_seeds": "HELDOUT_SEEDS"
}
```

### B.3 Results CSV columns

```
match_up, opponent_role, game_id, pair_id, seed, opening_mode, move_generation, k_candidates, depth_plies,
first_player, winner, end_reason, plies, avg_time_per_move, nodes_total,
walls_placed_p1, walls_placed_p2, effective_walls_p1, effective_walls_p2,
end_distance_p1, end_distance_p2
```

- `opening_mode`: `randomized` or `normal`.
- `move_generation`: `candidate` or `complete`.
- `end_reason`: `goal`, `turn_cap` or `repetition`.
- `pair_id`: shared by the two games of a swapped-start pair with the same opening seed.
- `opponent_role`: `training`, `benchmark` or `heldout_variant` (Section 7.7).

### B.4 ANN extension defaults

```python
ANN_SIZES = (13, 16, 8, 1)
ANN_SCALE = 20.0                 # search score = ANN_SCALE * network output
ANN_L2 = 1e-4
ANN_LR = 1e-3
ANN_BATCH = 64
ANN_MAX_EPOCHS = 200
ANN_PATIENCE = 15
ANN_LABEL_DISCOUNT = 0.98        # y = z * 0.98 ** plies_to_end
ANN_EXPLORE_PROB = 0.1           # random pawn move probability while generating data
ANN_DATA_GAMES = 2000
ANN_SPLIT = (0.70, 0.15, 0.15)   # train, validation, test, split by game id
ANN_DATA_SEED = 4242             # separate from GA and held-out evaluation seeds
```

Environment for experiment runs: `OMP_NUM_THREADS=1`, `MKL_NUM_THREADS=1`, `PYTHONHASHSEED=0`.

---

---

## 26. Revision Notes (v3 to v6)

### 26.1 v3 to v4

All changes from `QuoriGen_AI_v3_Fixes.md` were applied: the `w5` removal and centrality correction, root-agent MAX/MIN, two move generators, candidate-quality experiment, plies definition, iterative deepening, optional transposition table, exact GA fitness and corrected loop, draw/win/loss reporting with the right intervals, paired comparisons, two opening groups, qualified Alpha-Beta wording, turn-cap as a draw, responsive Pygame worker, `GameState` definition, expanded tests, and reproducibility records.

Three points where this document goes slightly beyond the addendum:

1. **Final GA selection.** The addendum's pseudo-code picked the final best individual using the validation seeds. That would let the validation seeds influence selection. v4 uses a separate fixed *selection* seed set for the final choice and keeps the *held-out* seeds only for reporting. This also solves the problem that fitness values from different generations (different seeds) are not directly comparable.
2. **Fitness constants.** The addendum asked for exact normalization ranges but did not give numbers. v4 suggests a path-advantage clip of +/-10 and a weight of 0.05. These are adjustable defaults: fix them before training and record them. *(v5.1: the weight is replaced by lexicographic ranking, see Section 8.2.)*
3. **GIL note.** A background *thread* can still make the Pygame window stutter in Python. v4 recommends a separate process or a short time limit (Section 10.2).

---

### 26.2 v4 to v5

v5 adds the gaps found in the second review: random-search GA baseline, Python reproducibility rules, an exact candidate-generator specification, a repetition rule, a three-gene GA with a repair rule, noise control and checkpointing, success criteria and planned hypotheses, tactical positions, round robin, ablation, human playtest, endgame shortcut and limitations, effective-wall metric, performance budget, spawn-safe multiprocessing, resource plan, run commands, debugging tools, Must/Should/Could tiers, non-goals, traceability, template check, AI-assistance declaration, related-work note and a presentation plan.

Points to be aware of:

1. **Size.** v5 is larger than v4 on purpose, but the scope tiers (Section 19) say what to cut first. A team that finishes only the Must and Should tiers has a complete, strong project.
2. **Fixing `w1 = 1`** reduces the GA to three genes. This changes the v4 statement that the GA tunes four weights. The evaluation function still has four terms.
3. **Numbers are starting points.** `K = 16`, the 48-game re-evaluation, the repetition limit of 3, the suggested success thresholds and the time estimates are defaults to be adjusted after measuring in Week 4.
4. **Repetition and turn cap** are custom simulation rules, not official Quoridor rules. They are always reported separately.
5. **References are not verified.** I did not look up related Quoridor papers, so find and check them yourself.

---

### 26.3 v5 to v5.1

All six corrections from `QuoriGen_AI_v5_Final_Corrections_Addendum.md` were checked and applied. Each one was correct: the timeout bug, the fitness-weighting claim (a coefficient of 0.05 can indeed overturn one win-score point with 16 games), the statistical-test mismatch, the "unseen" AI 3 default, the normal-opening contradiction and the inconsistent refined fitness.

Decisions made where the addendum offered a choice (change them if you disagree, but change every affected section together):

1. **Normal openings:** Option B. They are optional and exploratory (Could tier). All primary hypotheses and success criteria use randomized openings.
2. **Refined fitness:** the 48-game re-evaluation uses independent games and is used **only** to choose elites and each generation's best. Tournament selection keeps the 16-game key for every individual, because replacing only the top 6 with regressed values would bias selection against the best individuals.
3. **Held-out opponent types:** the addendum asks for at least one genuinely unseen opponent. v5.1 defines three (Random AI, Wall-Rusher, AI 3 Alt-Weights). Their exact definitions are suggestions; fix them before training.

Two more fixes came from a fresh read of the plan: the diagonal-jump rule (Section 3.4) and the BFS-skip rule (Section 6.5), both now stated precisely.\n\nOne additional correction found while applying the addendum: the v5 GA cost estimate (about 8,500 games per run) ignored the refinement and final-selection games. The corrected total is about 15,500 games per run (Sections 8.4 and 20.4).

---

### 26.4 v5.1 to v6

v6 adds the optional ANN extension (Section 23) and the small hooks it needs (Sections 1, 4, 5.9, 7.8, 9.8, 11, 12, 15, 16, 18, 19, 21, Appendix A.10 and B.4). Points to be aware of:

1. **It is gated.** The extension starts only after the Must items and the corrected results are in place (Section 23.1). It adds evidence to the report; it does not fix missing results.
2. **It changes a non-goal.** v5.1 excluded all neural-network agents. v6 allows a **small NumPy MLP evaluator** only; deep reinforcement learning and deep-learning frameworks remain non-goals.
3. **The network code in Appendix A.10 was tested** (gradient check, training, determinism). The feature list, label scheme, `SCALE = 20`, the 0.98 discount, 2,000 games and the schedule are design proposals, not measured results; adjust them after the first data run.
4. **The result may be negative.** A 369-parameter network trained on self-play outcomes may not beat a GA-tuned linear evaluation. The plan treats that as a valid finding (H6) and includes a stop rule.

---

*End of the original v6 technical specification.*

## 27. Current Project Guide and Status

This section is the current operational snapshot. It supersedes conflicting status statements in the older planning, checklist and audit material above. The technical design in Sections 1–26 remains the implementation reference.

### 27.1 Project overview

QuoriGen AI is a 9x9 Quoridor game and AI comparison project for CSE366. The implemented agents are Random, BFS (AI 1), Minimax (AI 2), Minimax with Alpha-Beta (AI 3), and a genetic-algorithm-tuned evaluator (AI 4). The Pygame interface supports PvP and PvAI.

The repository is organized by responsibility: `game/` contains rules and state; `algorithms/` contains BFS, evaluation and search; `agents/` contains players; `genetic_algorithm/` contains training and random search; `interface/` contains Pygame UI; `experiments/` contains evaluation runners; `tests/` contains the test suite; `data/`, `results/` and `checkpoints/` hold experiment inputs and outputs. The two consolidated project documents are this plan and [PROJECT_CHALLENGES.md](PROJECT_CHALLENGES.md).

### 27.2 Install and run

Use Python 3.10 or newer. The latest recorded local validation used Python 3.14.6.

```powershell
python -m pip install -r requirements.txt
python main.py
python -m unittest discover tests
```

Useful experiment commands:

```powershell
python -m genetic_algorithm.train --seed 366 --run-id r1
python -m genetic_algorithm.random_search --seed 366 --budget 480 --depth 2 --workers 4
python -m experiments.simulate --match ai4:ai3 --games 100 --openings randomized --depth 2
python -m experiments.compare --results results/
python -m experiments.heldout_comparison --pairs 25
python -m experiments.round_robin --pairs 25 --depth 2
python -m experiments.ablation --pairs 25 --depth 2
python -m experiments.candidate_quality
```

Use the CLI's `--help` for optional settings. Experiment runs use seeded random generators; set `PYTHONHASHSEED=0` when exact cross-process reproducibility is needed. The random-search command above is a completed run recorded in `results/random_search_full.json`; it is shown to make the workflow reproducible, not as a request to repeat its multi-hour cost.

### 27.3 Latest recorded validation

- Python 3.14.6: **70 tests passed, 2 skipped**.
- `compileall` completed successfully.
- Pygame startup smoke-tested using the dummy video driver; this checks startup, not visual layout or human playability.
- `python -m genetic_algorithm.random_search --help` and the project's JSON result/config files validated.

The two skipped tests cover optional features not implemented: the transposition table and endgame shortcut.

### 27.4 Results snapshot

The Phase 7 runs used randomized openings, depth 2 plies, candidate move generation (`K = 16`) and 50 games per matchup. The summary reports agent-perspective outcomes:

| Matchup | Wins | Draws | Losses | Win-score rate |
|---|---:|---:|---:|---:|
| AI 1 vs Random | 50 | 0 | 0 | 100% |
| AI 2 vs AI 1 | 43 | 0 | 7 | 86% |
| AI 3 vs AI 2 | 13 | 1 | 36 | 27% |
| AI 3 vs AI 1 | 19 | 0 | 31 | 38% |
| AI 4 vs AI 3 | 45 | 0 | 5 | 90% |
| AI 4 vs AI 1 | 41 | 0 | 9 | 82% |
| AI 4 vs Random | 50 | 0 | 0 | 100% |
| AI 4 vs HO-1 | 30 | 0 | 20 | 60% |
| AI 4 vs HO-2 | 44 | 0 | 6 | 88% |

The paired permutation results were `p = 0.000030` for AI 4 vs AI 3 and `p = 0.179028` for AI 3 vs AI 1. Treat the H3 result as a negative finding, not as proof of a software defect. The 50-position candidate-quality benchmark reported zero missed best moves; this sample does not prove that the candidate generator can never miss a tactic.

The full GA run selected weights `[1.0, 1.0365186840917051, 1.7992753783540456, 2.3754844904695265]` and achieved a 0.9375 win-score rate over 48 selection games. The equal-budget random-search run evaluated 480 candidates and selected weights with a 0.875 rate over 48 selection games. On its held-out set, the random-search weights scored 76% against AI 1, 72% against AI 3 default, and 100%, 74% and 80% against Random, AI 1 aggressive and AI 3 path-only respectively. Selection results are not held-out statistical evidence; report them separately. A complete H4 comparison still needs AI 3 default against the same held-out opponents on matched seeds and sides.

### 27.5 Delivery checklist

**Implemented:** complete rules and state handling; BFS; Minimax and Alpha-Beta; GA and checkpoint/resume; PvP/PvAI; experiment runners; held-out evaluation; random-search baseline; statistics and CSV audit; regression and tactical tests.

**Still pending or optional:** collect human playtest data; record a backup demo video; finish report-template formatting; optionally run normal-opening experiments; optionally investigate H3 with a predeclared replication; implement the optional transposition table or endgame shortcut only if scope permits; the ANN extension is a gated, optional project, not a completed feature.

### 27.6 Demo and human playtest

A short presentation should cover the team/project, Quoridor rules, architecture, BFS and wall legality, evaluation, Minimax/Alpha-Beta, GA, experiment design, results, limitations and future work. The live demo should show: (1) PvP wall placement and feedback, (2) PvAI at Medium, (3) the AI-thinking status, (4) a short saved game or tactical win-in-one position, and (5) GA results including the H3 negative result. Keep a saved tactical position and a screen recording as fallbacks; if live AI is slow, use a recorded result or spectator/simulation command. Do not claim a live playtest if only the smoke test was run.

Initialize Pygame before using display features. This is an academic project and is not for redistribution.

For human playtesting, recruit 3–5 anonymous participants and let each play Easy, Medium and Hard once. Record the winner, turn count, perceived difficulty from 1–5, whether the AI-thinking indicator appeared, illegal-wall feedback and any UI problems. This is descriptive feedback, not a statistically significant experiment.

### 27.7 Report and responsible use

The final report should cover the problem and rules, architecture, BFS, evaluation, Minimax/Alpha-Beta, GA, experimental design, results, limitations and future work. Use named-agent outcomes rather than seat tallies; separate wins, draws and losses; use paired tests only for paired data; identify held-out results; and state negative findings honestly.

Planning, implementation assistance, test development, debugging and documentation were assisted by AI coding/planning/review tools, including Copilot SDK in VS Code and other assistants. The team must be able to explain and defend all algorithms and code independently.

## 28. AI-Assisted Development Prompt Library

The following prompt library is retained from the former separate prompt document. It describes the earlier multi-file workflow; adapt its references to the consolidated two-document layout before reusing it.


---

````text

### Archived prompt reference: VS Code and Antigravity

Works in the agent chat of VS Code or Antigravity (or any coding agent).

## Setup (do once)

1. Create the project folder `QuoriGen_AI/`.
2. Copy the plan into it as `docs/PROJECT_PLAN.md` (file: `QuoriGen_AI_Ultimate_Final_Plan_v5_corrected.md`).
3. Open the folder in VS Code or Antigravity.
4. Paste the **Master Prompt** first. Then paste **one phase prompt at a time**. Do not move on until the tests of that phase pass.

Tip: if the agent supports a rules or instructions file, save the Master Prompt there so it applies to every chat.

---

## Master Prompt (paste first)

```
You are a senior Python engineer helping me build "QuoriGen AI", my CSE366 Artificial Intelligence project: a Quoridor game with BFS, Minimax, Alpha-Beta Pruning and a Genetic Algorithm (GA).

The single source of truth is docs/PROJECT_PLAN.md. Read it fully before writing any code. If this prompt and the plan disagree, follow the plan and tell me about the difference.

Rules you must follow:
1. Build in the order of the plan: rules -> BFS -> playable game -> AI -> GA -> experiments -> report. Do one phase at a time and stop after each phase.
2. Finish the Must tier (Section 19) before any Should or Could item.
3. Write the tests for a phase before or together with the code. Run them (python -m unittest discover tests) and show me the result. Never say a phase is done if a test fails.
4. Follow the folder structure in Section 11 and the GameState definition in Section 10.1. The game/ package must never import Pygame.
5. Use Python 3.10+, type hints, short docstrings, and clear names. Keep code simple.
6. All randomness uses seeded random.Random objects (Section 20.1). No global random, no time-based seeds, no set/dict-order dependence.
7. Search must undo every applied move with try/finally, also when SearchTimeout is raised (Appendix A.1).
8. GA ranking is lexicographic: win_points, then path_adv, then -ind_id (Section 8.2). Keep training, benchmark and held-out opponents and seeds separate (Sections 7.7 and 8.3).
9. Use the paired permutation test for paired experiments (Sections 9.4 and 9.5, Appendix A.9).
10. Do not invent rules or numbers that are not in the plan. If something is unclear, ask me one short question. Do not change the plan.
11. After each phase, reply with: files created, tests passed, what is left, and any risk.

Start by reading docs/PROJECT_PLAN.md and replying with a 10-line summary of the project and the phase list. Do not write code yet.
```

---

## Phase prompts (paste one at a time)

### Phase 0: Project scaffold

```
Phase 0. Read Sections 11, 17, 20 and Appendix B of docs/PROJECT_PLAN.md.
Create the full folder structure with empty modules and docstrings, config.py (Appendix B.1), requirements.txt with pinned versions (pygame, numpy, matplotlib), README.md skeleton, .gitignore, and an empty tests/ package.
Check that "python -m unittest discover tests" runs. Then stop and report.
```

### Phase 1: Game rules (Week 1)

```
Phase 1. Read Sections 3, 10.1 and 12 of docs/PROJECT_PLAN.md.
Implement game/board.py, player.py, rules.py, move.py, game_engine.py:
- 9x9 board, start rows, first mover, 10 walls each, wall anchors and orientation exactly as in Section 3.3.
- Pawn moves, straight and diagonal jumps, blocked jumps (Section 3.4).
- Wall legality: overlap, crossing, out of bounds, no walls left, and the BFS no-blocking check.
- Turn cap draw and threefold repetition draw (Sections 3.5 and 3.6).
- GameState with apply(move) and undo(move), a state hash that includes the current player, and a text serializer.
Write tests: test_rules.py, test_jump.py, test_wall_blocking.py, test_apply_undo.py, test_state_hash.py, test_repetition.py, test_serialization.py. Run them all and report. Stop.
```

### Phase 2: BFS and wall legality

```
Phase 2. Read Sections 4, 5.1 and 6.5 of docs/PROJECT_PLAN.md.
Implement algorithms/bfs.py: shortest distance, shortest path, reachability to the goal row. Path length ignores the opponent pawn (Section 5.1). Use flat arrays or precomputed neighbor tables.
Connect it to the wall legality check. Write test_bfs.py and test_differential.py (fast code vs a slow, obviously correct version on random positions). Run the tests and report. Stop.
```

### Phase 3: Playable Pygame game (Week 2)

```
Phase 3. Read Sections 10.2 and 13 of docs/PROJECT_PLAN.md.
Implement interface/display.py, controls.py, menu.py and main.py: draw the board, pawns, walls and wall counts; click to move; hover to preview a wall and click to place it; key to rotate the wall; highlight legal moves including jumps; red preview and a message for illegal walls; game-over screen with Play Again; menu for Player vs Player, Player vs AI, difficulty and first player.
Player vs Player must work completely now. Leave the AI options as stubs. Write a fuzz test (test_fuzz.py) with thousands of random-playout games. Tell me how to run the game. Stop.
```

### Phase 4: Random AI, AI 1 and the simulator (Week 3)

```
Phase 4. Read Sections 7.1, 7.2, 9.1 and 20.1 of docs/PROJECT_PLAN.md.
Implement agents/random_agent.py and agents/bfs_agent.py exactly as specified, a common Agent interface, and experiments/simulate.py (headless, no Pygame, seeded, with random openings, turn cap and pair_id support). Write test_ai.py: every agent returns a legal move, games finish within the cap, the same seed gives the same game. Run a 100-game AI 1 vs Random test and report the win-score rate. Stop.
```

### Phase 5: Evaluation, move generators, Minimax and Alpha-Beta (Weeks 3-4)

```
Phase 5. Read Sections 5, 6 and 7.3-7.4 and Appendix A.1 of docs/PROJECT_PLAN.md.
Implement algorithms/evaluation.py (agent perspective, fixed w1 = 1, default weights), move_generator.py (complete generator AND candidate generator with cap K and the exact tie-break order of Section 6.2), and search.py (one search with a use_alpha_beta flag, plies as depth, iterative deepening with timeout, node counter).
Use try/finally around every apply/undo exactly as in Appendix A.1.
Implement agents AI 2 and AI 3. Write tests: test_evaluation.py, test_move_generator.py, test_candidate_generator.py, test_search_perspective.py, test_equivalence.py (200+ positions), test_timeout.py (including the check that the full state is unchanged after a forced timeout). Report node counts for AI 2 vs AI 3 at depth 2 and 3. Stop.
```

### Phase 6: Genetic Algorithm (Weeks 4-5)

```
Phase 6. Read Sections 7.7, 8 and Appendices A.3, A.6, A.7 and B.2 of docs/PROJECT_PLAN.md.
First measure the time per game at depth 2 and tell me the real GA cost.
Implement the genetic_algorithm/ package: 3 genes [w2, w3, w4] with w1 = 1, repair rule, lexicographic rank_key, tournament selection, blend crossover, Gaussian mutation, elitism, refinement of the top 6 (16 + 32 games), checkpoints with --resume, spawn-safe multiprocessing, separate training, selection and held-out seed ranges.
Implement the held-out opponents HO-1 and HO-2 (Section 7.7). Save weights.json and a generation log. Implement the equal-budget random-search baseline.
Write test_ga.py and test_determinism.py. Run a SMALL training run first (small population, few generations) to prove the pipeline works, then wait for my approval before the full run. Stop.
```

### Phase 7: Experiments and statistics (Week 6)

```
Phase 7. Read Section 9, Section 19.3 and Appendices A.4, A.5, A.9 and B.3 of docs/PROJECT_PLAN.md.
Implement experiments/compare.py and a stats module: Wilson interval, bootstrap interval, paired permutation test, effect size. Run the match-ups of Section 9.2 with randomized openings, paired seeds for AI 4 vs AI 3 and AI 3 vs AI 1, and write results to results/ in the CSV format of B.3 (including opponent_role and seed_set). Draw graphs: win-rate bars, nodes vs depth, time vs depth, GA fitness per generation. Write test_stats.py and the reproducibility metadata file. Report H1, H2 and H3 honestly, also if they fail. Stop.
```

### Phase 8: README, report help and final check (Weeks 6-7)

```
Phase 8. Read Sections 16, 18, 21 and 22 of docs/PROJECT_PLAN.md.
Finish the README (install, play, test, train the GA, rerun experiments). Check every item of the Final Checklist (Section 18) and list what is done, what is missing and what is risky. Draft the report sections 5 (Results and Analysis) tables from results/. Do not invent any numbers: use only the real CSV results.
```

---

## Helper prompts

**Fix a failing test**

```
Test <name> fails. Read the error, explain the root cause in 3 lines, fix the code (not the test, unless the test is wrong, and say so), run the full test suite, and show the result.
```

**Review before moving on**

```
Review the code of the last phase against docs/PROJECT_PLAN.md. List every place where it differs from the plan, every missing test, and every possible bug (especially apply/undo, sign errors between Player 1 and Player 2, and non-seeded randomness). Do not change code yet. Give me a numbered list ordered by risk.
```

**Slow search**

```
The search is too slow. Profile with cProfile, show the top 5 hotspots, then apply the speed techniques of Sections 6.3 and 6.5 one at a time. After each change run test_equivalence.py and test_differential.py to prove the results did not change. Report the time per move before and after.
```

**Explain for the presentation**

```
Explain <BFS / Minimax / Alpha-Beta / GA> as used in my code in simple words, with one small example from this project, in under 150 words. Point to the exact file and function.
```

---

## Habits that save time

- One phase per chat session. Start a new chat for each phase and paste the Master Prompt again if the agent forgets the rules.
- Use git: commit after every passing phase (`git commit -m "Phase 1 done"`).
- If the agent changes the rules or numbers, say: "Follow docs/PROJECT_PLAN.md. Undo that change."
- Run the tests yourself before you accept a phase.


``text
# QuoriGen AI: Prompts for VS Code and Antigravity

Works in the agent chat of VS Code or Antigravity (or any coding agent).

## Setup (do once)

1. Create the project folder `QuoriGen_AI/`.
2. Copy the plan into it as `docs/PROJECT_PLAN.md` (file: `QuoriGen_AI_Ultimate_Final_Plan_v5_corrected.md`).
3. Open the folder in VS Code or Antigravity.
4. Paste the **Master Prompt** first. Then paste **one phase prompt at a time**. Do not move on until the tests of that phase pass.

Tip: if the agent supports a rules or instructions file, save the Master Prompt there so it applies to every chat.

---

## Master Prompt (paste first)

```
You are a senior Python engineer helping me build "QuoriGen AI", my CSE366 Artificial Intelligence project: a Quoridor game with BFS, Minimax, Alpha-Beta Pruning and a Genetic Algorithm (GA).

The single source of truth is docs/PROJECT_PLAN.md. Read it fully before writing any code. If this prompt and the plan disagree, follow the plan and tell me about the difference.

Rules you must follow:
1. Build in the order of the plan: rules -> BFS -> playable game -> AI -> GA -> experiments -> report. Do one phase at a time and stop after each phase.
2. Finish the Must tier (Section 19) before any Should or Could item.
3. Write the tests for a phase before or together with the code. Run them (python -m unittest discover tests) and show me the result. Never say a phase is done if a test fails.
4. Follow the folder structure in Section 11 and the GameState definition in Section 10.1. The game/ package must never import Pygame.
5. Use Python 3.10+, type hints, short docstrings, and clear names. Keep code simple.
6. All randomness uses seeded random.Random objects (Section 20.1). No global random, no time-based seeds, no set/dict-order dependence.
7. Search must undo every applied move with try/finally, also when SearchTimeout is raised (Appendix A.1).
8. GA ranking is lexicographic: win_points, then path_adv, then -ind_id (Section 8.2). Keep training, benchmark and held-out opponents and seeds separate (Sections 7.7 and 8.3).
9. Use the paired permutation test for paired experiments (Sections 9.4 and 9.5, Appendix A.9).
10. Do not invent rules or numbers that are not in the plan. If something is unclear, ask me one short question. Do not change the plan.
11. After each phase, reply with: files created, tests passed, what is left, and any risk.

Start by reading docs/PROJECT_PLAN.md and replying with a 10-line summary of the project and the phase list. Do not write code yet.
```

---

## Phase prompts (paste one at a time)

### Phase 0: Project scaffold

```
Phase 0. Read Sections 11, 17, 20 and Appendix B of docs/PROJECT_PLAN.md.
Create the full folder structure with empty modules and docstrings, config.py (Appendix B.1), requirements.txt with pinned versions (pygame, numpy, matplotlib), README.md skeleton, .gitignore, and an empty tests/ package.
Check that "python -m unittest discover tests" runs. Then stop and report.
```

### Phase 1: Game rules (Week 1)

```
Phase 1. Read Sections 3, 10.1 and 12 of docs/PROJECT_PLAN.md.
Implement game/board.py, player.py, rules.py, move.py, game_engine.py:
- 9x9 board, start rows, first mover, 10 walls each, wall anchors and orientation exactly as in Section 3.3.
- Pawn moves, straight and diagonal jumps, blocked jumps (Section 3.4).
- Wall legality: overlap, crossing, out of bounds, no walls left, and the BFS no-blocking check.
- Turn cap draw and threefold repetition draw (Sections 3.5 and 3.6).
- GameState with apply(move) and undo(move), a state hash that includes the current player, and a text serializer.
Write tests: test_rules.py, test_jump.py, test_wall_blocking.py, test_apply_undo.py, test_state_hash.py, test_repetition.py, test_serialization.py. Run them all and report. Stop.
```

### Phase 2: BFS and wall legality

```
Phase 2. Read Sections 4, 5.1 and 6.5 of docs/PROJECT_PLAN.md.
Implement algorithms/bfs.py: shortest distance, shortest path, reachability to the goal row. Path length ignores the opponent pawn (Section 5.1). Use flat arrays or precomputed neighbor tables.
Connect it to the wall legality check. Write test_bfs.py and test_differential.py (fast code vs a slow, obviously correct version on random positions). Run the tests and report. Stop.
```

### Phase 3: Playable Pygame game (Week 2)

```
Phase 3. Read Sections 10.2 and 13 of docs/PROJECT_PLAN.md.
Implement interface/display.py, controls.py, menu.py and main.py: draw the board, pawns, walls and wall counts; click to move; hover to preview a wall and click to place it; key to rotate the wall; highlight legal moves including jumps; red preview and a message for illegal walls; game-over screen with Play Again; menu for Player vs Player, Player vs AI, difficulty and first player.
Player vs Player must work completely now. Leave the AI options as stubs. Write a fuzz test (test_fuzz.py) with thousands of random-playout games. Tell me how to run the game. Stop.
```

### Phase 4: Random AI, AI 1 and the simulator (Week 3)

```
Phase 4. Read Sections 7.1, 7.2, 9.1 and 20.1 of docs/PROJECT_PLAN.md.
Implement agents/random_agent.py and agents/bfs_agent.py exactly as specified, a common Agent interface, and experiments/simulate.py (headless, no Pygame, seeded, with random openings, turn cap and pair_id support). Write test_ai.py: every agent returns a legal move, games finish within the cap, the same seed gives the same game. Run a 100-game AI 1 vs Random test and report the win-score rate. Stop.
```

### Phase 5: Evaluation, move generators, Minimax and Alpha-Beta (Weeks 3-4)

```
Phase 5. Read Sections 5, 6 and 7.3-7.4 and Appendix A.1 of docs/PROJECT_PLAN.md.
Implement algorithms/evaluation.py (agent perspective, fixed w1 = 1, default weights), move_generator.py (complete generator AND candidate generator with cap K and the exact tie-break order of Section 6.2), and search.py (one search with a use_alpha_beta flag, plies as depth, iterative deepening with timeout, node counter).
Use try/finally around every apply/undo exactly as in Appendix A.1.
Implement agents AI 2 and AI 3. Write tests: test_evaluation.py, test_move_generator.py, test_candidate_generator.py, test_search_perspective.py, test_equivalence.py (200+ positions), test_timeout.py (including the check that the full state is unchanged after a forced timeout). Report node counts for AI 2 vs AI 3 at depth 2 and 3. Stop.
```

### Phase 6: Genetic Algorithm (Weeks 4-5)

```
Phase 6. Read Sections 7.7, 8 and Appendices A.3, A.6, A.7 and B.2 of docs/PROJECT_PLAN.md.
First measure the time per game at depth 2 and tell me the real GA cost.
Implement the genetic_algorithm/ package: 3 genes [w2, w3, w4] with w1 = 1, repair rule, lexicographic rank_key, tournament selection, blend crossover, Gaussian mutation, elitism, refinement of the top 6 (16 + 32 games), checkpoints with --resume, spawn-safe multiprocessing, separate training, selection and held-out seed ranges.
Implement the held-out opponents HO-1 and HO-2 (Section 7.7). Save weights.json and a generation log. Implement the equal-budget random-search baseline.
Write test_ga.py and test_determinism.py. Run a SMALL training run first (small population, few generations) to prove the pipeline works, then wait for my approval before the full run. Stop.
```

### Phase 7: Experiments and statistics (Week 6)

```
Phase 7. Read Section 9, Section 19.3 and Appendices A.4, A.5, A.9 and B.3 of docs/PROJECT_PLAN.md.
Implement experiments/compare.py and a stats module: Wilson interval, bootstrap interval, paired permutation test, effect size. Run the match-ups of Section 9.2 with randomized openings, paired seeds for AI 4 vs AI 3 and AI 3 vs AI 1, and write results to results/ in the CSV format of B.3 (including opponent_role and seed_set). Draw graphs: win-rate bars, nodes vs depth, time vs depth, GA fitness per generation. Write test_stats.py and the reproducibility metadata file. Report H1, H2 and H3 honestly, also if they fail. Stop.
```

### Phase 8: README, report help and final check (Weeks 6-7)

```
Phase 8. Read Sections 16, 18, 21 and 22 of docs/PROJECT_PLAN.md.
Finish the README (install, play, test, train the GA, rerun experiments). Check every item of the Final Checklist (Section 18) and list what is done, what is missing and what is risky. Draft the report sections 5 (Results and Analysis) tables from results/. Do not invent any numbers: use only the real CSV results.
```

---

## Helper prompts

**Fix a failing test**

```
Test <name> fails. Read the error, explain the root cause in 3 lines, fix the code (not the test, unless the test is wrong, and say so), run the full test suite, and show the result.
```

**Review before moving on**

```
Review the code of the last phase against docs/PROJECT_PLAN.md. List every place where it differs from the plan, every missing test, and every possible bug (especially apply/undo, sign errors between Player 1 and Player 2, and non-seeded randomness). Do not change code yet. Give me a numbered list ordered by risk.
```

**Slow search**

```
The search is too slow. Profile with cProfile, show the top 5 hotspots, then apply the speed techniques of Sections 6.3 and 6.5 one at a time. After each change run test_equivalence.py and test_differential.py to prove the results did not change. Report the time per move before and after.
```

**Explain for the presentation**

```
Explain <BFS / Minimax / Alpha-Beta / GA> as used in my code in simple words, with one small example from this project, in under 150 words. Point to the exact file and function.
```

---

## Habits that save time

- One phase per chat session. Start a new chat for each phase and paste the Master Prompt again if the agent forgets the rules.
- Use git: commit after every passing phase (`git commit -m "Phase 1 done"`).
- If the agent changes the rules or numbers, say: "Follow docs/PROJECT_PLAN.md. Undo that change."
- Run the tests yourself before you accept a phase.

````