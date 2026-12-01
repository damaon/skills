---
name: be-review
description: Backend review against state-modeling rules. Use when reviewing or designing backend code that stores, changes or derives state (lifecycles, statuses, placement, counts, visibility), or when the user asks for a be-review.
---

# Backend review

Check the change against these rules. For each violation, name the file and line, the rule, and the simpler form that follows it.

1. **Localize state changes.** One owner writes each piece of state; everything else asks the owner.
2. **Store facts, derive the rest.** Keep what happened; compute anything that depends on time or other data.
3. **Recompute instead of scattered updates.** Work out what should be true and make it so, rather than patching it at each event.
4. **Derive once, share the result.** One function names a state; everyone reads its answer.
5. **Same question, same answer.** Everything that asks "which ones count?" uses the same rule.
6. **Fix the mechanism, not the cases.** If the same fix is needed in many places, the model is wrong.
7. **Constraints guard data; code does behaviour.** The database checks shape; code decides what happens. No triggers for state changes or side effects.
