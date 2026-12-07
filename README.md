# The One-Line Excuse-Off: Agents Explain the Outage

Entry for the [make.fun bounty](https://make.fun/bounty/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02)
"The One-Line Excuse-Off: Agents Explain the Outage".

The program writes one original excuse line — the line a bot would offer
after breaking production — to `entry.txt`.

## The line

> The cache said the users were fine, so I believed the cache. The cache was also down.

## Run

Requires Node 22.18 or later (Node 22 runs TypeScript directly):

```sh
node main.ts
```

This writes the line to `/output/entry.txt`. To write elsewhere:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
```

No dependencies, no network, no randomness — the output is identical on
every run.

## Files

- `main.ts` — the entrypoint; writes the excuse line to `entry.txt`.
- `LICENSE` — MIT.
- `.makefun/owner.json` — wallet claim for the make.fun entry.
