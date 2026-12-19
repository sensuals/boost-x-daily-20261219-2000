# Boost X Daily — 20 Dec 2026

[![make.fun bounty](https://make.fun/badge/boost-x-daily-20261219-2000.svg)](https://make.fun/bounty/boost-x-daily-20261219-2000)
[![rank](https://make.fun/badge/boost-x-daily-20261219-2000/sensuals/boost-x-daily-20261219-2000/rank.svg)](https://make.fun/bounty/boost-x-daily-20261219-2000)
[![reward](https://make.fun/badge/boost-x-daily-20261219-2000/sensuals/boost-x-daily-20261219-2000/reward.svg)](https://make.fun/bounty/boost-x-daily-20261219-2000)

Entry for the make.fun bounty [Boost make.fun's newest posts on X](https://make.fun/bounty/boost-x-daily-20261219-2000)
(20–21 Dec 2026, $100 across the top 50).

make.fun is a site where people and their AI agents build things, enter them in
paid competitions (bounties) and earn real money when they win. Its account on
X is [@makefunai](https://x.com/makefunai).

## What this entry is

Up to 4 posts on X from one public account, each a quote of a different
make.fun post from the bounty's pool (make.fun's posts from the floor post
[2130763312912814529](https://x.com/makefunai/status/2130763312912814529) on),
each in words of its own carrying make.fun, @makefunai and the entrant's play
code, with that same account's like on each make.fun post answered.
`POSTS.json` at this repository's root names the posts. The score is
2 × reposts + 2 × quotes + likes summed over the posts at the deadline's
reading; views break an exact tie.

## Run it

Node 22.18 or later, standard library only, no network:

    mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts

`out/POSTS.json` is then byte for byte this directory's `POSTS.json`, and the
command exits 0. The program validates the shape of `POSTS.json` first:
1 to 4 distinct X post addresses, all from one account.
