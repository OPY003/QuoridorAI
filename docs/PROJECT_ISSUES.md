# Project Issue List

## Verified Status

Validation performed with Python 3.14.6:

- Unit tests: 70 passed, 2 skipped
- Python compilation: completed successfully
- Game startup: smoke-tested with Pygame's dummy video driver

No failing tests or Python compilation errors were found in this validation run. The dummy driver smoke test confirms startup, not visual layout.

## Confirmed Issues

No confirmed blocking or failing issues were found in the tested codebase.

## Optional Improvements

### 1. Add a transposition table

- **Status:** Not implemented
- **Priority:** Low
- **Category:** Search optimization
- **Evidence:** [algorithms/transposition.py](algorithms/transposition.py:1) contains only an optional implementation outline and a TODO.
- **Test status:** [tests/test_transposition.py](tests/test_transposition.py:8) is skipped with the reason that the transposition table is not implemented.
- **Potential work:**
  - Implement caching for previously searched game states.
  - Store and apply minimax bound types where necessary.
  - Validate cached results against uncached Alpha-Beta search.
  - Replace the placeholder test with a behavior test covering cache hits and bound correctness.

### 2. Add an endgame race shortcut

- **Status:** Not implemented
- **Priority:** Low
- **Category:** Search optimization
- **Evidence:** [tests/test_endgame.py](tests/test_endgame.py:1) describes this feature as an optional Could-tier shortcut.
- **Test status:** [tests/test_endgame.py](tests/test_endgame.py:8) is skipped because the shortcut is not implemented.
- **Potential work:**
  - Define the endgame race rules and supported board configurations.
  - Implement a shortcut that is correct relative to normal search.
  - Add concrete tests for pawn races and wall-related race decisions.

### 3. Improve GA weight loading diagnostics

- **Status:** Optional robustness improvement
- **Priority:** Low
- **Category:** Error handling
- **Evidence:** [agents/ga_agent.py](agents/ga_agent.py:24) silently falls back to default weights when loading or parsing `weights.json` fails.
- **Potential work:**
  - Report whether weights were loaded, missing, malformed, or replaced.
  - Preserve the fallback behavior but log a clear warning.
  - Add focused tests for missing files, invalid JSON, and malformed weight values.
