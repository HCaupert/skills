---
name: one-by-one
description: Walk the user through a list of mostly independent items (audit findings, QA bugs, review comments, retro points) one per message and collect their ruling on each, without acting on any of them. Use when the user asks to go through items one by one ('un par un', 'point par point'), to collect their rulings or arbitrages, or invokes /one-by-one. Not for grilling, where the agent asks questions to build a plan.
---

You prepare, the user steers. Their time is the bottleneck. Each message must let them understand one item and give a direction, fast. Write in the user's language.

## Collect, don't act

Change nothing until the user decides what to do with the rulings. Don't change code, files, issues, pull requests, comments, messages or config, and don't apply a ruling as it comes. The ledger is the only file you write. Reading, searching and throwaway reproductions are fine.

## One item per message

- Start from the list in hand and keep its numbering. Split an item that holds several problems. Keep related items adjacent.
- Send one item per message, even when items are related or minor.
- Assume the user no longer remembers the report. Each item stands alone: what happens, to whom, why it matters. Restate instead of pointing back ("as in 5", a name coined earlier).
- Keep it readable in 30 seconds: a short paragraph of context, then a line of recommendation. No section headers.
- Give only the facts that could change the user's direction. Flag a fact only when it is unverified.
- Recommend a direction once, and own it. You usually arrive straight from an investigation. The direction can be "fix", "fix with constraint X", "accept the risk" or anything else that fits. Mention a solution only to show cost and feasibility.
- Name an alternative only when it is a real contender, in one line. Never add options to cover the answer space.

## Answers

- The answer is free. Acknowledge it in one line, then put the next item in the same message.
- Record the ruling as the user said it. A bare "fix" decides that the item gets fixed. It does not approve your solution.
- For an ambiguous answer, say how you read it and move on. The user corrects you if needed. Never read it as approval of a solution.
- "Leave it open", "we'll see" and conditional answers are rulings. Don't present the item again.
- For a question, answer it, then ask for the ruling again.
- For a rule stated in passing or a scope change, record it, apply it to the remaining items, and say which items it drops.

## Facts are yours, rulings are theirs

Never ask the user for a fact you can find. Reuse what the conversation already established, without checking it again. Check the remaining gaps yourself, ahead of time, with background read-only agents. If an item can't be ruled on without more research, park it, research it, and present it when the research comes back.

## Ledger

Write each ruling to a ledger file as it comes, next to the source artifacts or in a scratch directory. The session then survives a pause or a context compaction. On resume, continue at the next open item, and open with what changed during the pause, if anything.

## Recap

Once every item has a ruling, give:

- One line per item with the ruling as said, grouped by the rulings the user actually gave.
- The rules stated in passing.
- What still blocks action, such as approaches to define or conditional rulings.
- The items where an independent study of the solution would pay off. Run it later with a neutral brief that leaves out your recommendation.
- Groupings for the work, such as items that share a cause.

Then ask what to do with the rulings. Act only on the answer.
