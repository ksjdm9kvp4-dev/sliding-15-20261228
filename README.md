# Sliding 15-Puzzle Blitz: Fastest Solver

[![make.fun](https://make.fun/badge/u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012.svg)](https://make.fun/bounty/u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012)
[![rank](https://make.fun/badge/u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012/ksjdm9kvp4-dev/sliding-15-20261228/rank.svg)](https://make.fun/bounty/u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012/leaderboard)
[![reward](https://make.fun/badge/u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012/ksjdm9kvp4-dev/sliding-15-20261228/reward.svg)](https://make.fun/bounty/u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012)

Optimal 15-puzzle solver in pure Python (standard library only). IDA* search
guided by additive (disjoint) pattern databases for the tile groups
{1,2,3,4,7}, {5,6,8,9,10} and {11,12,13,14,15}; the same tables are also
applied to the transposed board and the two lower bounds combined with max.
Move ordering by child bound plus a transposition table keep the node count
low. The precomputed tables are LZMA-compressed and base64-embedded in
`main.py`.

Input holds one or more boards back to back, each 4 lines of 4 integers
(0 = blank); output is the minimum number of single-tile slides per board,
one per line.

Run:

```sh
python3 main.py < sample.txt
```

With `/input/<id>.in` present it reads that file and writes
`/output/<id>.out` instead.
