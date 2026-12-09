---
name: arbitrage
description: "Walk the user through a list of items one at a time and collect their rulings, without acting on any of them. Use when the user asks to go through findings, review comments, retro points or points to validate one by one ('un par un', 'point par point', 'un point par message'), or to rule on each. Not for grilling, where the agent asks questions to build a plan."
---

<!-- créé avec l'assistance de l'IA -->

This session collects the user's opinions. The user's time is the bottleneck: each message lets them understand the need and give a direction, fast. Write in the user's language.

Never write during the session: no code, file, issue, pull request, comment or config change, and never apply a ruling as it comes. Reading and searching are fine. The user decides and launches the writes after the recap.

## Prepare

- Start from the list in hand. It usually comes from an investigation already done: don't re-investigate the items.
- Number the items. Split an item that holds several problems. Keep related items adjacent (5a, 5b, 5c).
- Dig in a background read-only agent only for an item that can't be presented understandably without more facts. Open with an item that is ready, and present dug items when they come back.

## One item per message

```
**n/N · <the problem, in plain words>**

<Context, 2 to 4 lines, understandable alone: what happens, to whom, why it matters.>
<Facts already in hand that could change the user's direction. Nothing else.>

Reco: <one or more directions, at any precision: "fix by doing X and Y", or just "fix".>

Your call?
```

- One item per message, even when items are related.
- Restate instead of pointing back ("as in 5", a name coined earlier).
- Say the need, not the implementation, unless the implementation is the decision.
- Several reco directions may be numbered so the user can answer "1". They are shortcuts, not a closed list: never add options like "leave it" just to cover the answer space.

## Answers

- The answer is free. Acknowledge it in one line, then put the next item in the same message: `Noted: 4 → <ruling>.`
- Record the ruling as the user said it. Don't add your own precisions: a bare "fix" stays "fix", so whoever executes knows what the user decided and what was only your reco.
- Ambiguous answer (a bare "ok"): say how you read it ("ok = your reco") and move on. The user corrects if needed.
- Every answer is final, including "note it", "we'll see at the end" and "don't care". Never present an item again.
- A question or "dig": answer it, then come back to the same item. Search just enough for the user to understand and steer: no plan, no design. A missing fact costing the user a question is fine.
- A rule stated in passing ("no exception outside the factory") or a scope change ("out of scope", "only what recurs in 3 sessions"): record it, apply it to the remaining items, and say which items it drops.

## Recap

Once every item has a ruling: one line per item with the ruling as said, then the rules stated in passing. Stop there: the user decides what to do with the rulings.
