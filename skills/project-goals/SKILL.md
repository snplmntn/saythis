---
name: project-goals
description: "Measure a project and its parts against goals with a number, a date and a limit on what may get worse, or set the first ones. Use when the user asks what to work on next, whether something is working or how to measure it, when prioritizing or cutting scope, and for /project-goals. Skip for debugging and for a task already chosen."
---

# Project goals

A goal says what is measured, its value today, the target, the date, what must not get worse, and what happens if it is missed. "Improve sign-up" says none of that.

## Find them

Read the project's `GOALS.md`. If there is none, look in `PRODUCT.md`, `README.md` and the plan or roadmap files in `docs/`. The newer statement wins.

## Measure

1. Get today's value from its source, such as analytics, the database, tests or logs. Give the source and the date.
2. If you can't reach the source, write "unknown" and say where the number would come from. Never estimate it.
3. Check what must not get worse before you call anything a success. If it got worse, lead with that.
4. Compare the progress made with the time used. Look for a plainer cause than the work, such as a season, one big customer or a change in counting.
5. For one part of the project, name the number that part controls and how it moves the main goal.

## Choose the work

Recommend the work that moves the goal furthest behind its target, and say what it pushes back. If a request moves no goal, say so. The user can drop it or name the goal that is missing.

**Reply:** the verdict or recommendation first, then each goal it rests on with today's value, target and date.

## Set the first ones

1. Propose one main goal that shows people get what the project is for. Then propose one for each main part, and say how it moves the main goal.
2. Prefer numbers the project already records. For one it doesn't, name the smallest thing to start recording.
3. For each, ask how the number could go up while people are worse off. That is what must not get worse.
4. Leave the target and date as proposals and give the reason for each.
5. Show the list. Once the user agrees, save it to the file that already holds goals, or to `GOALS.md`.

When a date passes, report hit or missed, then do what the goal says happens next.
