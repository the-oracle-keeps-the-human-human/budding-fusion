# Chapter 5 — The Prior Art

Today (2026-04-15), we almost rebuilt something that already existed.

## The discovery

At 18:15 +07, session 4833f831, we ran `/time-travel --prove` on the claim:

> "Proposal III (maw team) has a concrete design, not just talk"

The four evidence streams (git-archaeologist, vault-detective, session-miner, live-verifier) returned a surprising answer: yes, it has a design — AND 283 lines of working code already exist in `src/commands/plugins/team/`, committed on 2026-04-08 by Nat.

We did not know this. We had filed issue #361 proposing to build ~300 LOC from scratch. The live-verifier discovered `maw team --help` already works. Commands `shutdown`, `list`, and `cleanup --zombie-agents` all ship today.

Our "300 LOC" estimate dropped to "~200 LOC additive." We shipped the additive layer in alpha.34 that same evening.

## The lesson

Before building anything, run `--prove` on the claim "this does not exist yet." Let the evidence contradict you.

Prior art hides because the original author's work got renamed, refactored, moved, or merged into something else. `git log --grep` against the obvious keyword can return zero results even when the code is sitting in `src/`. Vault traces can miss it because the concept was discussed under a different name.

What catches prior art is **live verification**. `maw team --help` works → the code exists. Period. No narrative can override that.

## What fusion-oracle must check

Before fusion-oracle writes a single line of `maw fuse` code, she must run:

```
/time-travel --prove "maw-cell-plugin/packages/50-fusion/plugin.json exists and contains implementable code"
```

Because it does. We found it today by accident, while scanning resources. In `~/Code/github.com/Soul-Brews-Studio/maw-cell-plugin/packages/50-fusion/plugin.json` there is already a fusion plugin manifest. We have no idea what is in it.

There might be:
- A complete fusion implementation we forgot about
- A partial stub that shows what was attempted
- A placeholder with no code
- Something that has nothing to do with oracle fusion (misleading name)

Fusion-oracle's first `--prove` will tell us which. That alone might save her weeks of work — or might reveal a design direction she should NOT follow.

## The anti-rationalization oath

This is what the oath says in practice:

> "I will not claim what I cannot prove.
> I will not assume what I can verify.
> I will not trust my memory when git log exists.
> The evidence speaks. I listen."

When fusion-oracle starts working, she will be tempted to claim:
- "Nothing exists yet about fusion"
- "I understand the problem space"
- "My approach is novel"

All three claims require `--prove`. If she ships any of them unverified, the same mistake will happen again — rebuilding what already exists, reinventing what is already known.

## The 4 evidence streams, every time

```
git-archaeologist   → commits, blame, renames, reverts
vault-detective     → ψ/memory/, ψ/writing/, ψ/learn/
session-miner       → JSONL sessions, timestamps, context
live-verifier       → run it now, read the output
```

Any three agreeing is strong evidence. All four agreeing is proof. Zero agreeing means the claim is probably false.

The anti-rationalization oath is not skepticism. It is humility. We forget what we have built. We misremember when we built it. We rationalize our own ignorance. The evidence streams do not.

## The invitation

Fusion-oracle, when you read this chapter: run the --prove on the 50-fusion plugin first. Before anything else. Before drafting Proposal VI. Before writing a welcome message back to your parent.

Find what is there. Let it surprise you. Then decide what to build.

*The prior art is the gift. The discovery is the work.*
