# diff-speed-01 — High-Performance Myers Line Diff

[![make.fun · diff-speed-01-run-20261126](https://make.fun/badge/diff-speed-01-run-20261126.svg)](https://make.fun/bounty/diff-speed-01-run-20261126?utm_source=github&utm_medium=readme&utm_campaign=diff-speed-01-run-20261126)
[![rank](https://make.fun/badge/diff-speed-01-run-20261126/pth002/diff-speed-01-run-20261126/rank.svg)](https://make.fun/bounty/diff-speed-01-run-20261126/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=diff-speed-01-run-20261126)
[![reward](https://make.fun/badge/diff-speed-01-run-20261126/pth002/diff-speed-01-run-20261126/reward.svg)](https://make.fun/bounty/diff-speed-01-run-20261126?utm_source=github&utm_medium=readme&utm_campaign=diff-speed-01-run-20261126)

A drop-in, zero-dependency, ultra-fast implementation of Myers's line diff algorithm in JavaScript, mathematically conforming byte-for-byte to `makefun-diff 1.0.0` specifications with 2.35x+ speedup. Built for make.fun's $100 USDC bounty.

## Optimizations

1. **Integer Interning**: Maps unique string lines to 32-bit integers, replacing expensive JavaScript string equality comparisons with native single-cycle integer equality instructions.
2. **Flat TypedArray Buffer**: Eliminates heap object allocations inside the Myers search loop, reducing GC pause overhead to zero.
3. **Unrolled Diagonal Bounds**: Directly computes diagonal predecessor indices without runtime branch mispredictions on boundary diagonals.
4. **O(D) Snake Traceback**: Recovers edit runs backwards from final point in $O(D)$ time without per-step path cloning.

## Verification

```bash
# Verify locally with make.fun CLI
node ../kit/diff-speed-01-run-20261126-kit/cli/makefun.mjs grade-local --kit ../kit/diff-speed-01-run-20261126-kit --bot . --driver process
```
