---
name: say-this
description: Shared meanings for 100 short engineering phrases (shift left, sweep for siblings, tracer bullet, coyote time and more). Use when the user says one of these phrases, asks which phrase fits a problem they describe, or asks what they keep typing.
---

# Say This

The user steers you with short phrases. [phrases.md](phrases.md) says what each one asks for. Read the entry for the phrase they used, then do exactly that, on what they pointed at.

- A phrase sets how far to go. "Sweep for siblings" covers every place with the same flaw; "minimal diff" covers one.
- When they name no target, use the thing you were just working on and say which one you took.
- When they name no finish, end with something they can check: the output, the failing test, the list of places.
- When the phrase does not fit, say so in one sentence and name the one that does. Each entry has a "Not when" line.

When they describe a problem and ask for the word, find it under "By what goes wrong" in phrases.md. Give one phrase, what it will do here, and the exact prompt to send.

When they ask what they keep typing, or for an audit of their prompts, follow [audit.md](audit.md).
