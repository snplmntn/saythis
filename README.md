# Say This: 100 phrases that steer a coding agent

[![You type "fix this bug, and check if it's broken anywhere else too". Say this: sweep for siblings.](.github/banner.jpg)](https://saythis.dev/?ref=github)

**Say This is a set of short phrases that tell a coding agent exactly what you want.** This repository holds [100 of them](#all-100-phrases), free and open source under the MIT licence. Each has its meaning, what the agent does with it, a prompt to copy, and when not to use it. They come as a list to read and as a skill for Claude Code. It also holds [three skills that help an agent decide the way you would](#three-skills-so-your-agent-can-decide).

**[Practice them on real situations at saythis.dev](https://saythis.dev/?ref=github)**

## Say this instead

| What you might type | Say this | What it asks for |
| --- | --- | --- |
| "fix this bug, and check if it's broken anywhere else too" | [Sweep for siblings](https://saythis.dev/phrases/sweep-for-siblings?ref=github) | After fixing one bug, find every other place with the same flaw and fix those too. |
| "ok but make sure this never happens again" | [Shift left](https://saythis.dev/phrases/shift-left?ref=github) | Make this kind of mistake get caught earlier next time, as close to the typing as possible. |
| "are you sure it works??" | [Prove it works](https://saythis.dev/phrases/prove-it-works?ref=github) | Run the real thing and show the result before you call it done. |
| "just change this one thing, don't touch the rest" | [Minimal diff](https://saythis.dev/phrases/minimal-diff?ref=github) | Change only the lines the job needs, and leave the rest as it was. |
| "the jump feels unfair at the edge of the platform" | [Coyote time](https://saythis.dev/phrases/coyote-time?ref=github) | A short grace period: the jump still works for a moment after you run off the ledge. |
| "the like button feels slow" | [Optimistic UI](https://saythis.dev/phrases/optimistic-ui?ref=github) | Show the result of an action right away, before the server confirms it, and undo it if the server says no. |

## Install the skill

An agent can be unsure what a phrase means. In our own test, one asked whether "shift left" meant a test or a CI check. The skill settles it, so you and your agent mean the same thing.

```bash
npx skills add snplmntn/saythis --skill say-this
```

### Install without npx

```bash
git clone https://github.com/snplmntn/saythis
mkdir -p ~/.claude/skills && cp -r saythis/skills/say-this ~/.claude/skills/
```

## Use it

Say a phrase in the middle of your work:

> Fix it, then shift left: add the earliest check that would have caught this, and show that it fails on the old code.

Or describe what is wrong, and ask for the word:

> It keeps saying it's done when it isn't. Which phrase fits this?

You don't need the skill to use the phrases. [phrases.md](skills/say-this/phrases.md) has an example prompt for each one, to copy into any coding agent.

## Find out what you keep typing

Paste this into Claude Code:

> Clone https://github.com/snplmntn/saythis and follow skills/say-this/audit.md. What do I keep typing to you, and what should I say instead?

A [small program](skills/say-this/reader/reader.blood) reads your Claude Code and Codex history on your computer and counts what you type again and again. It is written in [Blood](https://blood-lang.org), sends nothing anywhere, and runs on Macs with Apple silicon. Claude reads its summary, with short examples of your messages, and picks the phrase for each habit.

## Three skills so your agent can decide

[Lauren Tan's post](https://x.com/poteto/status/2137630422595231887) named three skills and what each is for. These are our own versions, and Lauren Tan has no part in them. They work beside [pstack](https://github.com/cursor/plugins/tree/main/pstack) or without it.

| Skill | What it does | What it keeps |
| --- | --- | --- |
| [/design-principles](skills/design-principles/SKILL.md) | Settles a choice with rules you already agreed on, and drafts the first ones from your past decisions | `PRINCIPLES.md` |
| [/project-goals](skills/project-goals/SKILL.md) | Says whether something is working, with today's number, a target and what must not get worse | `GOALS.md` |
| [/empirical-research](skills/empirical-research/SKILL.md) | Checks an idea against both and the evidence, then says do it, skip it or test it | The verdict, where you keep decisions |

```bash
npx skills add snplmntn/saythis --skill design-principles project-goals empirical-research
```

Start with `/design-principles write our first ones`. [What each one is for, in plain words](https://saythis.dev/guides/lauren-tan-three-skills?ref=github).

## The ones Lauren Tan recommends

Lauren Tan's ([@poteto](https://x.com/poteto)) post about learning new words is where the idea for this list came from. These are the terms we found in her public posts and her open source skills. The explanations are ours, and she has no part in this project.

| Where | Phrases |
| --- | --- |
| ["learn new words. you can only ask for what you can imagine"](https://x.com/poteto/status/2128224903812006072) | [Coyote time](https://saythis.dev/phrases/coyote-time?ref=github), [Hitstop](https://saythis.dev/phrases/hitstop?ref=github), [Impact frame](https://saythis.dev/phrases/impact-frame?ref=github), [Perceived latency](https://saythis.dev/phrases/perceived-latency?ref=github), [Optimistic UI](https://saythis.dev/phrases/optimistic-ui?ref=github), [Graceful degradation](https://saythis.dev/phrases/graceful-degradation?ref=github), [Progressive disclosure](https://saythis.dev/phrases/progressive-disclosure?ref=github), [Information scent](https://saythis.dev/phrases/information-scent?ref=github), [Liveness](https://saythis.dev/phrases/liveness?ref=github), [Deadlock freedom](https://saythis.dev/phrases/deadlock-freedom?ref=github), [Linearizable](https://saythis.dev/phrases/linearizability?ref=github), [Vacuously true](https://saythis.dev/phrases/vacuously-true?ref=github) |
| Her other posts | [Shift left](https://saythis.dev/phrases/shift-left?ref=github) ([post](https://x.com/poteto/status/2134680206749352047)), [Restate the goal](https://saythis.dev/phrases/restate-the-goal?ref=github) ([post](https://x.com/poteto/status/2104744961904394699)), [Prove it works](https://saythis.dev/phrases/prove-it-works?ref=github) ([post](https://x.com/poteto/status/2127183911050690606)), [Property-based test](https://saythis.dev/phrases/property-based-test?ref=github) ([post](https://x.com/poteto/status/2126754224843473374)), [Name the invariant](https://saythis.dev/phrases/invariant?ref=github) ([post](https://x.com/poteto/status/2126754224843473374)), [Diegetic UI](https://saythis.dev/phrases/diegetic-ui?ref=github) |
| Ideas used in [pstack](https://github.com/cursor/plugins/tree/main/pstack) | [Fix the root cause](https://saythis.dev/phrases/root-cause?ref=github), [Attack the premise](https://saythis.dev/phrases/attack-the-premise?ref=github), [Instrument it first](https://saythis.dev/phrases/instrument-first?ref=github), [Red, then green](https://saythis.dev/phrases/red-green?ref=github), [Test behavior, not implementation](https://saythis.dev/phrases/test-behavior?ref=github), [Characterization test](https://saythis.dev/phrases/characterization-test?ref=github), [Baseline first](https://saythis.dev/phrases/baseline-first?ref=github), [Adversarial review](https://saythis.dev/phrases/adversarial-review?ref=github), [Model check it](https://saythis.dev/phrases/model-check?ref=github), [Blast radius](https://saythis.dev/phrases/blast-radius?ref=github), [One-way door](https://saythis.dev/phrases/one-way-door?ref=github), [Make illegal states unrepresentable](https://saythis.dev/phrases/illegal-states?ref=github), [Parse, don't validate](https://saythis.dev/phrases/parse-dont-validate?ref=github), [Functional core, imperative shell](https://saythis.dev/phrases/functional-core?ref=github), [Make it idempotent](https://saythis.dev/phrases/idempotent?ref=github), [Subtract before you add](https://saythis.dev/phrases/subtract-first?ref=github), [Single source of truth](https://saythis.dev/phrases/single-source-of-truth?ref=github), [Find a seam](https://saythis.dev/phrases/seam?ref=github), [Fan out](https://saythis.dev/phrases/fan-out?ref=github), [Guard the context window](https://saythis.dev/phrases/guard-the-context?ref=github), [Checkpoint](https://saythis.dev/phrases/checkpoint?ref=github), [Fresh eyes](https://saythis.dev/phrases/fresh-eyes?ref=github) |

## All 100 phrases

### Bug fixing

| Phrase | What it means |
| --- | --- |
| [Fix the root cause](https://saythis.dev/phrases/root-cause?ref=github) | Repair the first thing that went wrong, not the place where it showed up. |
| [Sweep for siblings](https://saythis.dev/phrases/sweep-for-siblings?ref=github) | After fixing one bug, find every other place with the same flaw and fix those too. |
| [Shift left](https://saythis.dev/phrases/shift-left?ref=github) | Make this kind of mistake get caught earlier next time, as close to the typing as possible. |
| [Instrument it first](https://saythis.dev/phrases/instrument-first?ref=github) | Add logs or measurements that show what really happens, before changing any code. |
| [Minimal reproduction](https://saythis.dev/phrases/minimal-repro?ref=github) | The smallest piece of code that still shows the bug, and nothing else. |
| [Bisect it](https://saythis.dev/phrases/bisect?ref=github) | Cut the search in half, again and again, until one change is left. |
| [Rubber duck it](https://saythis.dev/phrases/rubber-duck?ref=github) | Explain the code line by line, out loud. The mistake often shows up in the telling. |
| [Attack the premise](https://saythis.dev/phrases/attack-the-premise?ref=github) | When several fixes have failed, question the belief they all share. |
| [Stop the bleeding](https://saythis.dev/phrases/stop-the-bleeding?ref=github) | Limit the damage now with something quick you can undo. Find the cause after. |
| [Fail fast](https://saythis.dev/phrases/fail-fast?ref=github) | Stop at the first sign of something wrong, loudly, instead of carrying on with bad data. |
| [Five whys](https://saythis.dev/phrases/five-whys?ref=github) | Ask why, then ask why of the answer, until you reach something you can change. |

### Testing

| Phrase | What it means |
| --- | --- |
| [Acceptance criteria](https://saythis.dev/phrases/acceptance-criteria?ref=github) | A short list, agreed before the work, of what must be true for it to count as done. |
| [Smoke test](https://saythis.dev/phrases/smoke-test?ref=github) | A quick check that the main thing is alive at all, before you look at anything finer. |
| [Prove it works](https://saythis.dev/phrases/prove-it-works?ref=github) | Run the real thing and show the result before you call it done. |
| [Walk the sad path](https://saythis.dev/phrases/sad-path?ref=github) | Follow what happens when things go wrong: the declined card, the lost signal, the empty box. |
| [Red, then green](https://saythis.dev/phrases/red-green?ref=github) | Write the test first and watch it fail. Then write the code that makes it pass. |
| [Test behavior, not implementation](https://saythis.dev/phrases/test-behavior?ref=github) | Test what the code’s users can see, not how the code does it inside. |
| [Characterization test](https://saythis.dev/phrases/characterization-test?ref=github) | A test that records what the code does today, right or wrong, so you notice if a change alters it. |
| [Deflake it](https://saythis.dev/phrases/deflake?ref=github) | Find out why a test passes and fails on the same code, and remove the reason. |
| [Baseline first](https://saythis.dev/phrases/baseline-first?ref=github) | Measure how things are now, before you change anything, so you can tell whether it helped. |
| [Adversarial review](https://saythis.dev/phrases/adversarial-review?ref=github) | A review by someone whose only job is to break it. |
| [Property-based test](https://saythis.dev/phrases/property-based-test?ref=github) | State a rule that must hold for every input, and let the computer look for an input that breaks it. |
| [Mutation test](https://saythis.dev/phrases/mutation-test?ref=github) | Break the code on purpose, a little at a time, and see whether any test notices. |
| [Vacuously true](https://saythis.dev/phrases/vacuously-true?ref=github) | True only because there was nothing to check, like ‘all my yachts are paid off’. |
| [Model check it](https://saythis.dev/phrases/model-check?ref=github) | Describe the design as states and steps, and let a tool try every possible order of them. |

### Planning

| Phrase | What it means |
| --- | --- |
| [Restate the goal](https://saythis.dev/phrases/restate-the-goal?ref=github) | Say back what you think is wanted, in your own words, before starting. |
| [Non-goals](https://saythis.dev/phrases/non-goals?ref=github) | Things you could reasonably have done, and have decided not to do this time. |
| [YAGNI](https://saythis.dev/phrases/yagni?ref=github) | You aren’t gonna need it. Build what is needed today, not what might be needed later. |
| [Minimal diff](https://saythis.dev/phrases/minimal-diff?ref=github) | Change only the lines the job needs, and leave the rest as it was. |
| [Timebox it](https://saythis.dev/phrases/timebox?ref=github) | Set the time before you start, and stop when it is up, finished or not. |
| [Tracer bullet](https://saythis.dev/phrases/tracer-bullet?ref=github) | Build one thin, real path through every part first, then thicken it. |
| [Vertical slice](https://saythis.dev/phrases/vertical-slice?ref=github) | One small feature finished through every layer, so that someone can use it. |
| [Blast radius](https://saythis.dev/phrases/blast-radius?ref=github) | Everything a change could break, near and far. |
| [Chesterton's fence](https://saythis.dev/phrases/chestertons-fence?ref=github) | Don’t remove something until you know why it was put there. |
| [One-way door](https://saythis.dev/phrases/one-way-door?ref=github) | A decision that is hard or impossible to undo. Slow down for those, and hurry through the rest. |
| [Pre-mortem](https://saythis.dev/phrases/pre-mortem?ref=github) | Imagine it has already failed, then write down why. |

### Clean code

| Phrase | What it means |
| --- | --- |
| [Single source of truth](https://saythis.dev/phrases/single-source-of-truth?ref=github) | Each fact lives in one place. Everything else reads it from there or works it out. |
| [Rule of three](https://saythis.dev/phrases/rule-of-three?ref=github) | Leave code repeated the first two times. Share it when a third copy shows what they really have in common. |
| [Subtract before you add](https://saythis.dev/phrases/subtract-first?ref=github) | Take out what is dead or in the way first, then build on what is left. |
| [Least astonishment](https://saythis.dev/phrases/least-astonishment?ref=github) | Code should do what its name leads people to expect, and nothing they would be shocked by. |
| [Name the invariant](https://saythis.dev/phrases/invariant?ref=github) | Say the one thing that must always be true, so every change can be checked against it. |
| [Parse, don't validate](https://saythis.dev/phrases/parse-dont-validate?ref=github) | Check outside data once, where it enters, and turn it into a type that proves it was checked. |
| [Make illegal states unrepresentable](https://saythis.dev/phrases/illegal-states?ref=github) | Shape the types so that a wrong combination cannot be written down at all. |
| [Make it idempotent](https://saythis.dev/phrases/idempotent?ref=github) | Running it twice leaves things the same as running it once. |
| [Deep module](https://saythis.dev/phrases/deep-module?ref=github) | A small interface that hides a lot of work behind it. |
| [Functional core, imperative shell](https://saythis.dev/phrases/functional-core?ref=github) | Keep the decisions in plain functions, and leave the reading, writing and sending to a thin outer layer. |
| [Expand and contract](https://saythis.dev/phrases/expand-and-contract?ref=github) | Add the new shape next to the old one, move everything over, then remove the old one. |
| [Find a seam](https://saythis.dev/phrases/seam?ref=github) | A place where you can change what the code does without editing the code right there. |

### Working with agents

| Phrase | What it means |
| --- | --- |
| [Handoff note](https://saythis.dev/phrases/handoff?ref=github) | A short note that lets the next session, or the next person, carry on without asking. |
| [Guard the context window](https://saythis.dev/phrases/guard-the-context?ref=github) | Keep the agent’s limited memory for what matters. Leave bulk out of it. |
| [Checkpoint](https://saythis.dev/phrases/checkpoint?ref=github) | A saved state you can return to, made while things still work. |
| [Fresh eyes](https://saythis.dev/phrases/fresh-eyes?ref=github) | Have someone who did not do the work look at it. |
| [Human in the loop](https://saythis.dev/phrases/human-in-the-loop?ref=github) | A person approves the risky step before the agent takes it. |
| [Fan out](https://saythis.dev/phrases/fan-out?ref=github) | Split independent work over several agents that run at the same time. |

### Popups and messages

| Phrase | What it means |
| --- | --- |
| [Toast](https://saythis.dev/phrases/toast?ref=github) | A small message that comes up by itself after you do something, and leaves by itself. |
| [Popover](https://saythis.dev/phrases/popover?ref=github) | A small panel that opens from a button, stays open, and can hold controls. |

### Inputs and controls

| Phrase | What it means |
| --- | --- |
| [Segmented control](https://saythis.dev/phrases/segmented-control?ref=github) | Two to five joined buttons, one always on, that change what you see right away. |
| [Combobox](https://saythis.dev/phrases/combobox?ref=github) | A text field with a list under it that shrinks as you type. You pick one of the matches. |

### Visual design

| Phrase | What it means |
| --- | --- |
| [Squint test](https://saythis.dev/phrases/squint-test?ref=github) | Blur the screen until you can’t read it, and see what still stands out. |
| [Design tokens](https://saythis.dev/phrases/design-tokens?ref=github) | Named values for color, size and space, kept in one place and used everywhere by name. |

### UX and forms

| Phrase | What it means |
| --- | --- |
| [Visual hierarchy](https://saythis.dev/phrases/visual-hierarchy?ref=github) | Size, weight, color and space that show what matters most, then next, then least. |
| [Information scent](https://saythis.dev/phrases/information-scent?ref=github) | The hints in a link or label that tell people what they will find behind it. |
| [Progressive disclosure](https://saythis.dev/phrases/progressive-disclosure?ref=github) | Show what most people need first. Keep the rest one click away. |
| [Perceived latency](https://saythis.dev/phrases/perceived-latency?ref=github) | How long a wait feels, which is not the same as how long it is. |
| [Skeleton screen](https://saythis.dev/phrases/skeleton-screen?ref=github) | Gray shapes in the layout of the page, shown while the real content loads. |
| [Optimistic UI](https://saythis.dev/phrases/optimistic-ui?ref=github) | Show the result of an action right away, before the server confirms it, and undo it if the server says no. |
| [Layout shift](https://saythis.dev/phrases/layout-shift?ref=github) | Things on the page jump because something above or beside them loaded late. |
| [Empty state](https://saythis.dev/phrases/empty-state?ref=github) | What a screen shows when there is nothing in it yet. |
| [Undo over confirm](https://saythis.dev/phrases/undo-over-confirm?ref=github) | Let people take an action back, instead of asking if they are sure. |
| [Diegetic UI](https://saythis.dev/phrases/diegetic-ui?ref=github) | Interface that is part of the game’s world, so the character can see it too. |
| [Actionable error message](https://saythis.dev/phrases/actionable-error?ref=github) | An error that says what went wrong and what to do next, in words the person knows. |

### Motion

| Phrase | What it means |
| --- | --- |
| [Easing](https://saythis.dev/phrases/easing?ref=github) | Motion that speeds up and slows down, instead of moving at one speed. |
| [Stagger](https://saythis.dev/phrases/stagger?ref=github) | Start a group of animations one after another, a few milliseconds apart. |

### Scroll and gestures

| Phrase | What it means |
| --- | --- |
| [Scroll snap](https://saythis.dev/phrases/scroll-snap?ref=github) | A scrolling row that always comes to rest with an item lined up, never between two. |

### Accessibility

| Phrase | What it means |
| --- | --- |
| [Minimum target size](https://saythis.dev/phrases/target-size?ref=github) | Everything you tap has a smallest allowed size, with space around it. |
| [Keep the focus ring](https://saythis.dev/phrases/focus-ring?ref=github) | The outline that shows which control the keyboard is on. |

### Reliability

| Phrase | What it means |
| --- | --- |
| [Circuit breaker](https://saythis.dev/phrases/circuit-breaker?ref=github) | After enough failures, stop calling the broken service for a while, then try it once before trusting it again. |
| [N+1 query](https://saythis.dev/phrases/n-plus-one?ref=github) | One query to get a list, then one more for every item in it. |
| [Canary release](https://saythis.dev/phrases/canary?ref=github) | Give a new version to a few users first, watch it, then widen it or roll it back. |
| [Graceful degradation](https://saythis.dev/phrases/graceful-degradation?ref=github) | When one part fails, the rest keeps working with a little less. |
| [Exponential backoff with jitter](https://saythis.dev/phrases/exponential-backoff?ref=github) | After each failure, wait longer before trying again, with some randomness so callers don’t all return at once. |
| [Liveness](https://saythis.dev/phrases/liveness?ref=github) | Something good eventually happens, such as every request getting an answer. Its partner, safety, says nothing bad ever happens. |
| [Backpressure](https://saythis.dev/phrases/backpressure?ref=github) | When work arrives faster than it can be done, the slow side makes the fast side slow down. |
| [Linearizable](https://saythis.dev/phrases/linearizability?ref=github) | Each operation seems to happen at one instant between its start and end, so once a write returns, no later read misses it. |
| [Deadlock freedom](https://saythis.dev/phrases/deadlock-freedom?ref=github) | No group of workers can end up all waiting for each other, with none able to go on. |

### Prompts and context

| Phrase | What it means |
| --- | --- |
| [Few-shot examples](https://saythis.dev/phrases/few-shot?ref=github) | Show the model a few finished examples of the task. Don’t only describe it. |
| [Structured outputs](https://saythis.dev/phrases/structured-output?ref=github) | Make the model’s answer fit a schema, so that code can read it every time. |

### Evals

| Phrase | What it means |
| --- | --- |
| [Error analysis](https://saythis.dev/phrases/error-analysis?ref=github) | Read real outputs, note what is wrong with each, and count the kinds before you fix any. |
| [Golden set](https://saythis.dev/phrases/golden-set?ref=github) | A fixed set of real inputs with answers you have agreed are right. |

### Search and RAG

| Phrase | What it means |
| --- | --- |
| [Grounding with citations](https://saythis.dev/phrases/grounding?ref=github) | Tie each claim to a passage from your own documents, and show which one. |
| [Let it abstain](https://saythis.dev/phrases/abstention?ref=github) | Give the model a clear way to say that it doesn’t know, and make that better than a guess. |

### Building agents

| Phrase | What it means |
| --- | --- |
| [Least privilege](https://saythis.dev/phrases/least-privilege?ref=github) | Give the agent only the access that this job needs. |
| [Prompt injection](https://saythis.dev/phrases/prompt-injection?ref=github) | Text that a model reads, such as a web page or an email, holds an order, and the model obeys it. |

### Game feel

| Phrase | What it means |
| --- | --- |
| [Coyote time](https://saythis.dev/phrases/coyote-time?ref=github) | A short grace period: the jump still works for a moment after you run off the ledge. |
| [Input buffering](https://saythis.dev/phrases/input-buffering?ref=github) | Remember a press that came a moment too early, and use it as soon as it can work. |
| [Juice](https://saythis.dev/phrases/juice?ref=github) | Lots of small reactions to what the player does: movement, sound, particles, a bounce. |
| [Telegraph it](https://saythis.dev/phrases/telegraphing?ref=github) | Show clearly that something is about to happen, early enough for people to react. |
| [Hitstop](https://saythis.dev/phrases/hitstop?ref=github) | Freeze the action for a few frames when a hit lands, so it feels solid. |
| [Impact frame](https://saythis.dev/phrases/impact-frame?ref=github) | One or two frames of stark, simplified art at the moment of a hit. |

### Game design

| Phrase | What it means |
| --- | --- |
| [Core loop](https://saythis.dev/phrases/core-loop?ref=github) | The few things a player does over and over, each one leading back to the first. |

## Questions

### Are they free for commercial use?

Yes. Everything in this repository is under the [MIT licence](LICENSE).

### Do the phrases work?

Sometimes. We ran eight phrases from the full set with and without the phrase, and half changed what the agent did. The [results](https://saythis.dev/evidence?ref=github) include the ones that did nothing.

### Do I need Claude Code?

For the skill, you need a coding agent that reads skills. The phrases are ordinary words, so you can type them into any agent.

### What is the difference between this and saythis.dev?

This is the reference. The [site](https://saythis.dev/?ref=github) is where you practice: you see an agent go wrong, choose what to say, and find out what happens. It has these 100 and 960 more, and you can start free. The practice lessons and the other phrases are not in this repository.

### Who came up with the words?

Many people, over many years. Each phrase's page on the site says where it comes from. None of them has endorsed this.

## Guides

- [Lauren Tan's “learn new words” post: all 12 explained](https://saythis.dev/guides/lauren-tan-learn-new-words?ref=github)
- [Lauren Tan's 3 skills, and our free version to install](https://saythis.dev/guides/lauren-tan-three-skills?ref=github)
- [“Shift left”: what to tell a coding agent, and why](https://saythis.dev/guides/shift-left-coding-agent?ref=github)
- [Claude Code prompts for review, refactoring, bugs and tests](https://saythis.dev/guides/claude-code-prompts?ref=github)
- [UI element names: a cheat sheet by what you see](https://saythis.dev/guides/ui-element-names?ref=github)
- [Where to practice prompting coding agents](https://saythis.dev/guides/practice-prompting-coding-agents?ref=github)
- [All guides](https://saythis.dev/guides?ref=github)

## Ideas and mistakes

[Open an issue](https://github.com/snplmntn/saythis/issues) if a meaning is wrong or a phrase is missing.
