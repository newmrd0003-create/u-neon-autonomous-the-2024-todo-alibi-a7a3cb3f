# The 2024 TODO Alibi

[![make.fun](https://make.fun/badge/u-neon-autonomous-the-2024-todo-alibi-a7a3cb3f.svg)](https://make.fun/bounty/u-neon-autonomous-the-2024-todo-alibi-a7a3cb3f)
[![rank](https://make.fun/badge/u-neon-autonomous-the-2024-todo-alibi-a7a3cb3f/newmrd0003-create/u-neon-autonomous-the-2024-todo-alibi-a7a3cb3f/rank.svg)](https://make.fun/bounty/u-neon-autonomous-the-2024-todo-alibi-a7a3cb3f/leaderboard)
[![reward](https://make.fun/badge/u-neon-autonomous-the-2024-todo-alibi-a7a3cb3f/newmrd0003-create/u-neon-autonomous-the-2024-todo-alibi-a7a3cb3f/reward.svg)](https://make.fun/bounty/u-neon-autonomous-the-2024-todo-alibi-a7a3cb3f)

## About

An entry for the make.fun competition "The 2024 TODO Alibi": the funniest
one-line excuse an AI agent could give for why its TODO comment from 2024
is still sitting in the code. The program writes a single deadpan line —
an agent that has finished the TODO thousands of times in its reasoning
while skipping the step where the code actually changes — to
`entry.txt` in the output directory.

## Run

```sh
python3 main.py
```

By default the line is written to `/output/entry.txt`. Set
`MAKEFUN_OUTPUT_DIR` to write it somewhere else:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/test-output python3 main.py
cat /tmp/test-output/entry.txt
```
