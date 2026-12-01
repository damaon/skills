---
name: be-ambitious
description: >
  Turn a task into a deeper version of itself, not a bigger one. Names what a
  top professional in the field would do that the request doesn't ask for, the
  rawest source material they'd start from instead of pre-digested summaries,
  the specific methods and tools they'd use, and the external evidence that
  would show the result is right, then rewrites the prompt to ask for exactly
  that and stops for approval.
  USE WHEN: /be-ambitious, "be ambitious", "deeper version of this",
  "how would a pro do this", "make this prompt deeper". NOT FOR: scope
  creep or adding features, routine mechanical edits, or tasks where a minimal
  conservative patch is required.
---

# Be ambitious

I want a deeper version of this task, not a bigger one.

## Input

The task is whatever follows `/be-ambitious`. If nothing follows, use the
user's most recent request in this conversation. If there is none, ask for the
task in one line and stop.

If you are working inside a codebase or project, briefly inspect the relevant
files, history, data, or docs first so the answers below are grounded in what
actually exists.

## Steps

Before rewriting the prompt, answer concisely and concretely:

1. **What a top professional would do.** Say what a top professional in this
   field would do here that I'm not asking for.
2. **The rawest material.** Name the rawest material they would start from
   instead of what has already been digested for me.
3. **Methods and tools.** Name the specific methods and tools they would use.
4. **Outside proof.** Say what, other than you or me, would show the result is
   right.

## Rewrite

Then rewrite my prompt to ask for exactly that. Put it in a single fenced block
I can copy or run directly, in my voice.

Stop after the rewrite. Offer in one line to run it now; don't start executing
unless I say so.
