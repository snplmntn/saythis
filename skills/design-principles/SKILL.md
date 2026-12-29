---
name: design-principles
description: "Settle a product or design choice with the project's own written principles, write the first ones, or test whether an agent can decide with them. Use before building a new feature, screen, flow, API or copy, when choosing between options, when the user states a principle or overrules a choice, and for /design-principles. Skip for typos, mechanical edits and bugs with one obvious fix."
---

# Design principles

A principle is a choice made once that settles later ones: "One main button on each screen, because people use this with one hand. Costs us: shortcuts for experts." It has to be able to say no to something. "Keep it simple" can't.

## Find them

Read the project's `PRINCIPLES.md`. If there is none, look in `AGENTS.md`, `CLAUDE.md`, `PRODUCT.md`, `DESIGN.md`, `README.md` and `docs/`. The newer and more specific statement wins.

## Decide

1. Quote the one to three principles that bear on this choice, each with its file.
2. Take the option they favor. When two disagree, the higher one in the file wins. Say so.
3. If the request breaks a principle, name the conflict and work out a version that fits. The user decides whether the principle changes.
4. If no principle applies, choose from the user's goal and label the choice as your judgment.

Make the call without asking when a principle settles it and it is easy to undo. Ask first when it spends money, deletes data, reaches users, or is listed under "Ask first".

**Reply:** the decision first, then the principles behind it and what would change it.

## Write the first ones

1. Read the docs, recent commits, reverts and review comments. Look for choices made the same way at least twice.
2. Draft three to seven, most important first. Each gets one line for the choice and its reason, one for what it costs, and one for the past decisions it comes from. Mark a principle that rests on a single decision.
3. Cut any line that would not have settled a real decision.
4. Show the list. Once the user agrees, save it to the file that already holds principles, or to `PRINCIPLES.md`, with an "Ask first" list at the end.

## Test them

Before an agent decides alone, take five to ten past decisions that the principles were not written from. Give a fresh agent the principles and each question, without the outcome. Compare its choice and its reason with the real ones. Report "7 of 9 matched" and what each miss needs: a new principle, a clearer one, or a line under "Ask first".

## Keep them current

When the user overrules you, or the same kind of question comes up a second time, propose one new or changed principle and the case it would have settled. Save it once the user agrees, and remove the line it replaces.
