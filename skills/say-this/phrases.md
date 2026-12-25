# Phrases

## By what goes wrong

- The bug keeps coming back: Shift left, Fix the root cause, Sweep for siblings, Five whys, Make illegal states unrepresentable, Single source of truth
- It fixes one place and misses the rest: Sweep for siblings, Single source of truth
- It hides the error instead of fixing it: Fix the root cause, Five whys, Minimal reproduction, Fail fast
- It keeps trying the same failed fix: Instrument it first, Minimal reproduction, Bisect it, Rubber duck it, Attack the premise, Timebox it, Error analysis
- It says done, but it isn't: Prove it works, Adversarial review, Fresh eyes, Instrument it first, Acceptance criteria, Smoke test, Red, then green, Baseline first, Vacuously true
- The tests pass and prove nothing: Walk the sad path, Red, then green, Test behavior, not implementation, Deflake it, Property-based test, Mutation test, Vacuously true, Functional core, imperative shell, Find a seam, Shift left, Model check it, Liveness, Golden set
- It breaks something else: Smoke test, Characterization test, Blast radius, Chesterton's fence, One-way door, Pre-mortem, Expand and contract, Human in the loop, Canary release, Golden set, Least privilege, Prompt injection, Bisect it, Stop the bleeding, Adversarial review, Minimal diff, Least astonishment, Name the invariant, Circuit breaker, Graceful degradation
- It writes far too much code: Non-goals, YAGNI, Minimal diff, Rule of three, Subtract before you add, Timebox it, Deep module
- It builds the wrong thing: Acceptance criteria, Restate the goal, Rubber duck it, Non-goals, Tracer bullet, One-way door, Pre-mortem, Human in the loop, Few-shot examples, Core loop
- It builds everything at once and nothing works: Tracer bullet, Vertical slice, Checkpoint, Expand and contract, Fan out, Canary release
- The code is hard to change: Least astonishment, Deep module, Design tokens, Test behavior, not implementation, Characterization test, Rule of three, Subtract before you add, Parse, don't validate, Functional core, imperative shell, Find a seam, Make illegal states unrepresentable
- Bad data keeps getting in: Fail fast, Single source of truth, Name the invariant, Parse, don't validate, Make illegal states unrepresentable, Make it idempotent, Linearizable, Structured outputs, Property-based test, Prompt injection
- The app feels slow: Baseline first, Perceived latency, Skeleton screen, Optimistic UI, Layout shift, N+1 query, Input buffering
- The screen is confusing: Squint test, Visual hierarchy, Information scent, Progressive disclosure, Empty state, Undo over confirm, Actionable error message, Walk the sad path, Toast, Popover, Segmented control, Combobox, Layout shift
- It feels lifeless: Diegetic UI, Easing, Stagger, Coyote time, Juice, Telegraph it, Hitstop, Impact frame, Input buffering
- It loses the thread in long sessions: Handoff note, Guard the context window, Fan out, Checkpoint, Fresh eyes
- It breaks when things get busy: Stop the bleeding, Model check it, Circuit breaker, Graceful degradation, Exponential backoff with jitter, Liveness, Backpressure, Deadlock freedom, Make it idempotent, N+1 query, Linearizable
- It looks off and I can't say why: Scroll snap, Squint test, Design tokens
- Some people can't use it: Minimum target size, Keep the focus ring
- People stop playing: Core loop
- It builds the wrong kind of control: Toast, Popover, Segmented control, Combobox
- The animation feels wrong: Scroll snap
- The model makes things up: Grounding with citations, Let it abstain
- The model's answers vary: Few-shot examples, Structured outputs, Error analysis

## Bug fixing

### Fix the root cause

Repair the first thing that went wrong, not the place where it showed up.

- Do: Traces the bad value back through the code to where it was made, and changes that. It stops adding checks around the crash.
- Example: Fix the root cause. Show me where the bad value is first created before you change anything.
- Not when: Production is down. Stop the bleeding first, then come back for the cause.

### Sweep for siblings

After fixing one bug, find every other place with the same flaw and fix those too.

- Do: Searches the project for the same pattern, lists each match, and fixes the ones that share the flaw.
- Example: Fix it, then sweep for siblings: find every other place with the same flaw, list them, and fix them.
- Not when: You need a tiny, safe change right now. Ask for a list only, and fix the rest later.

### Shift left

Make this kind of mistake get caught earlier next time, as close to the typing as possible.

- Do: After the fix, adds a check at the earliest point that can catch it: a type, then a lint rule, then a test, then CI.
- Example: Fix it, then shift left: add the earliest check that would have caught this, and show that it fails on the old code.
- Not when: It was a one-off typo. A check for that costs more than the mistake.

### Instrument it first

Add logs or measurements that show what really happens, before changing any code.

- Do: Prints the real values at each step, runs it, and reads them. The fix then rests on something seen.
- Example: Instrument it first. Log the value at each step, run it, and show me the output before you change anything.
- Not when: A failing test already shows you the wrong value.

### Minimal reproduction

The smallest piece of code that still shows the bug, and nothing else.

- Do: Strips the case down until removing anything more makes the bug vanish. What is left usually points at the cause.
- Example: Before fixing it, make a minimal reproduction: the smallest script that still fails.
- Not when: You can already see the wrong line. Just fix it.

### Bisect it

Cut the search in half, again and again, until one change is left.

- Do: Tests the middle of the history or the code, keeps the half with the bug, and repeats. Ten steps cover a thousand commits.
- Example: It worked last Friday. Bisect the commits since then and show me the one that broke it.
- Not when: It never worked. There is no good version to start from.

### Rubber duck it

Explain the code line by line, out loud. The mistake often shows up in the telling.

- Do: Says what each line does and what it should do, and stops where the two differ. It changes nothing yet.
- Example: Rubber duck this function: explain each line, and stop where what it does is not what we want.
- Not when: The bug depends on live data you can’t see by reading.

### Attack the premise

When several fixes have failed, question the belief they all share.

- Do: Writes down what every failed fix assumed, then tests that one sentence before trying anything else.
- Example: Three fixes failed. Attack the premise: write down what they all assumed, and test that first.
- Not when: This is the first try. You need a failure or two before there is a pattern.

### Stop the bleeding

Limit the damage now with something quick you can undo. Find the cause after.

- Do: Rolls back, turns the feature off or blocks the bad input before it studies anything.
- Example: Stop the bleeding first: roll back or switch it off. Then we find the cause.
- Not when: Nobody is being hurt. A quick patch would only hide the evidence.

### Fail fast

Stop at the first sign of something wrong, loudly, instead of carrying on with bad data.

- Do: Replaces silent defaults with an error at the point where the problem starts.
- Example: Fail fast here: if the config is missing a value, throw at startup and name it.
- Not when: A person is mid-task. Keep their work, and tell them what went wrong.

### Five whys

Ask why, then ask why of the answer, until you reach something you can change.

- Do: Writes a chain of causes instead of stopping at the first one, and proposes a fix at the end of the chain.
- Example: Do a five whys on this outage. Stop at the first cause we can change.
- Not when: Several causes met at once. One chain will hide the others.

## Testing

### Acceptance criteria

A short list, agreed before the work, of what must be true for it to count as done.

- Do: Turns a vague request into yes or no checks, asks you about the gaps, and builds until each one passes.
- Example: Write the acceptance criteria first, as yes or no checks. Wait for my OK, then build.
- Not when: You don’t know yet what you want. Try something small first, then write them.

### Smoke test

A quick check that the main thing is alive at all, before you look at anything finer.

- Do: Starts the real app, tries one or two vital things, and stops everything if they fail. It takes seconds, not an hour.
- Example: Add a smoke test after each deploy: load the home page and log in. If either fails, roll back.
- Not when: You need to know that the details are right. It only tells you that the lights are on.

### Prove it works

Run the real thing and show the result before you call it done.

- Do: Uses the feature the way a person would, and shows you the output. A green build or ‘should work’ no longer counts.
- Example: Before you say done, prove it works: run it for real and show me what came out.
- Not when: Running it is the danger, such as a live payment or a mass email. Use a test account.

### Walk the sad path

Follow what happens when things go wrong: the declined card, the lost signal, the empty box.

- Do: Lists the ways each step can fail, tries them one by one, and checks what the person sees and what gets saved.
- Example: Walk the sad path of checkout: declined card, lost connection, item sold out. Show me each screen.
- Not when: The normal case doesn’t work yet. Get that going first.

### Red, then green

Write the test first and watch it fail. Then write the code that makes it pass.

- Do: Adds a test for the missing behavior, runs it to see the right failure, and only then changes the code until it passes.
- Example: Red, then green: write a test that fails because of this bug, show me the failure, then fix it.
- Not when: You are still finding out what to build. Try things first, and test what you keep.

### Test behavior, not implementation

Test what the code’s users can see, not how the code does it inside.

- Do: Goes in through the public way, checks the result that comes out, and stops asserting on private helpers and calls.
- Example: Test behavior, not implementation: a test should survive a rewrite that gives the same result.
- Not when: The call itself is the result, such as sending one email and not two.

### Characterization test

A test that records what the code does today, right or wrong, so you notice if a change alters it.

- Do: Runs the old code on a range of inputs, saves the answers as tests, and only then starts to change it.
- Example: Pin this function with characterization tests first. Then refactor it, and keep every one of them passing.
- Not when: The behavior is what you want to change. Test the new behavior instead.

### Deflake it

Find out why a test passes and fails on the same code, and remove the reason.

- Do: Runs the test many times, looks for timers, shared data or test order, fixes that, and shows a long clean streak.
- Example: Deflake this test: find what makes it random, fix that, and show me 200 passes in a row. No retries.
- Not when: It fails every time. That is an ordinary failure, and it may be right.

### Baseline first

Measure how things are now, before you change anything, so you can tell whether it helped.

- Do: Runs the measurement on the old version, writes the number down, makes the change, and measures the same way again.
- Example: Baseline first: time the build three times as it is now, then change one thing and time it again.
- Not when: The gain is obvious to anyone, such as deleting a five second sleep.

### Adversarial review

A review by someone whose only job is to break it.

- Do: Stops grading the style and hunts for the input, the timing or the missing check that makes the change fail.
- Example: Do an adversarial review of this change. Assume it has a bug, and show me the input that triggers it.
- Not when: It is a rough draft. Everything breaks at that stage, and you will learn nothing new.

### Property-based test

State a rule that must hold for every input, and let the computer look for an input that breaks it.

- Do: Generates many inputs you would not have thought of, checks the rule on each, and shrinks a failure to a small example.
- Example: Write a property-based test: for any list, sorting twice gives the same result as sorting once.
- Not when: You can’t state a rule without writing the function again. Use a few good examples.

### Mutation test

Break the code on purpose, a little at a time, and see whether any test notices.

- Do: Flips a comparison or deletes a line, runs the tests, and lists every break that got through. Those are your gaps.
- Example: Run a mutation test on the pricing module, and list each change that no test caught.
- Not when: The test suite is slow or barely exists. Write the obvious tests first.

### Vacuously true

True only because there was nothing to check, like ‘all my yachts are paid off’.

- Do: Looks at how many things a check really looked at, and makes it fail when that number is zero.
- Example: Is this test vacuously true? Print how many pages it checked, and fail if it is none.
- Not when: Nothing to check is a fine result, such as a day with no orders.

### Model check it

Describe the design as states and steps, and let a tool try every possible order of them.

- Do: Writes a small model of the system, says what must never happen, and gets back the exact steps that make it happen.
- Example: Model check the sync design: two devices, any order of edits. Show me the steps that lose an edit, if any.
- Not when: It runs one step at a time with nothing in parallel. Ordinary tests will do.

## Planning

### Restate the goal

Say back what you think is wanted, in your own words, before starting.

- Do: Gives you one or two sentences to say yes or no to. A misunderstanding shows up there, not in the finished work.
- Example: Before you start, restate the goal in one sentence, and say what you would not do.
- Not when: The request can only mean one thing. Let it get on with it.

### Non-goals

Things you could reasonably have done, and have decided not to do this time.

- Do: Writes down what is out, so nobody builds it, argues about it or expects it.
- Example: Non-goals for this change: no mobile layout, no new settings, no change to the old page.
- Not when: The job is one small, clear edit. The list would be longer than the work.

### YAGNI

You aren’t gonna need it. Build what is needed today, not what might be needed later.

- Do: Drops the options, layers and settings that have no user yet, and builds the plain version of what you asked for.
- Example: YAGNI: we send one kind of email. No template engine, no queue, no settings.
- Not when: Adding it later would mean breaking something public or moving a lot of data.

### Minimal diff

Change only the lines the job needs, and leave the rest as it was.

- Do: Makes the smallest edit that does the job. It mentions other things it would like to fix, and leaves them alone.
- Example: Minimal diff: fix the typo and touch nothing else. Tell me what else you noticed.
- Not when: The small edit would be a hack on top of a hack. Clean up first, as its own change.

### Timebox it

Set the time before you start, and stop when it is up, finished or not.

- Do: Works until the limit, then stops and reports what it found and what is left. You decide whether it is worth more.
- Example: Timebox it to 30 minutes. Then stop, whatever the state, and tell me what you know.
- Not when: It has to be finished, such as a security fix. Then it takes as long as it takes.

### Tracer bullet

Build one thin, real path through every part first, then thicken it.

- Do: Connects all the layers with the least code that works, runs one real case through them, and fills in the rest from there.
- Example: Fire a tracer bullet: one photo from the app to storage and back, with real code. Nothing else yet.
- Not when: You only have a question to answer. Write throwaway code for that.

### Vertical slice

One small feature finished through every layer, so that someone can use it.

- Do: Cuts the work by what a person can do, not by layer. Each piece has its own screen, logic and data, and ships alone.
- Example: Build this in vertical slices. First slice: see the list of recipes, from database to screen.
- Not when: The job really is one layer, such as moving to a new database.

### Blast radius

Everything a change could break, near and far.

- Do: Lists who depends on the thing you are changing, inside the project and outside it, and says what happens to each.
- Example: Before you change it, map the blast radius: who reads this field, in this repo or anywhere else?
- Not when: Nothing else uses it, and one look can show you that.

### Chesterton's fence

Don’t remove something until you know why it was put there.

- Do: Looks up the history of the odd line, finds the reason, and only then says whether it can go.
- Example: Chesterton's fence: before you delete that check, find the commit that added it and tell me why.
- Not when: You have looked and there is no reason to be found. Then take it out, and watch.

### One-way door

A decision that is hard or impossible to undo. Slow down for those, and hurry through the rest.

- Do: Sorts the choices by how hard they are to reverse, asks you about the hard ones, and just picks on the easy ones.
- Example: Which of these are one-way doors? Ask me about those. Decide the others yourself.
- Not when: You can undo it this afternoon. Pick one and go.

### Pre-mortem

Imagine it has already failed, then write down why.

- Do: Turns ‘any concerns?’ into a list of likely causes, and gives each one a check or a way back before you begin.
- Example: Do a pre-mortem: it's Monday and the move failed. Give me the five likeliest reasons and how we'd see each one coming.
- Not when: It is cheap to try and easy to undo. Trying will teach you more.

## Clean code

### Single source of truth

Each fact lives in one place. Everything else reads it from there or works it out.

- Do: Picks one owner for the value, turns the copies into reads or calculations, and deletes them.
- Example: Make the plans table the single source of truth for prices. The pricing page and the emails should read from it.
- Not when: The copy is a record of the past. An invoice should keep the price that was paid, not follow today’s.

### Rule of three

Leave code repeated the first two times. Share it when a third copy shows what they really have in common.

- Do: Leaves two similar pieces alone. When a third turns up, it pulls out only what all three share.
- Example: Follow the rule of three: keep these two forms separate until a third one needs the same thing.
- Not when: The copies are one fact, such as a tax rate. Two of those is already one too many.

### Subtract before you add

Take out what is dead or in the way first, then build on what is left.

- Do: Looks for code to delete before writing any: unused paths, old flags, doubled checks. The new work then has less to fit around.
- Example: Subtract before you add: remove the old export path and its flag first, then build the new one.
- Not when: You don’t know why the code is there. Find out before you delete it.

### Least astonishment

Code should do what its name leads people to expect, and nothing they would be shocked by.

- Do: Renames or reshapes whatever would surprise a caller, and moves hidden side effects out into the open.
- Example: Check this API for least astonishment: list every function that does more, or less, than its name says.
- Not when: People already rely on the odd behavior. Changing it now would be the bigger surprise.

### Name the invariant

Say the one thing that must always be true, so every change can be checked against it.

- Do: Writes the rule in one sentence, then looks for each place that could break it.
- Example: Name the invariant for account balances, then show me each place in this code that could break it.
- Not when: People still disagree about the rule. Settle what you want first.

### Parse, don't validate

Check outside data once, where it enters, and turn it into a type that proves it was checked.

- Do: Puts one parser where the data comes in. It returns a precise type or an error, so the code behind it can stop checking again.
- Example: Parse, don't validate: turn the request body into a typed Order at the route, and pass only that Order on.
- Not when: The value never leaves the function that reads it. A plain if is enough.

### Make illegal states unrepresentable

Shape the types so that a wrong combination cannot be written down at all.

- Do: Replaces loose flags and optional fields with one type per real case. The compiler then rejects the combinations that make no sense.
- Example: An upload is idle, loading, failed or done. Make illegal states unrepresentable, so two of those can never be true at once.
- Not when: The bad data comes from outside your code. A type cannot stop a bad request. Parse it at the edge first.

### Make it idempotent

Running it twice leaves things the same as running it once.

- Do: Gives each request or job a key and remembers the ones already done, so a repeat changes nothing.
- Example: Make the payment webhook idempotent. Save the event id in the same transaction, so a repeat changes nothing.
- Not when: The repeat is a real second request. Two coffees ordered a minute apart are two coffees.

### Deep module

A small interface that hides a lot of work behind it.

- Do: Moves the steps, their order and the special cases inside, and leaves callers with one or two plain calls.
- Example: Make this a deep module: one sendInvoice(orderId) call, with the template, the PDF and the retries hidden inside.
- Not when: Callers really do need to control the steps. Hide those and you end up with a pile of options instead.

### Functional core, imperative shell

Keep the decisions in plain functions, and leave the reading, writing and sending to a thin outer layer.

- Do: Splits the code in two: functions that take data and return a decision, and a small outer part that carries it out.
- Example: Use a functional core, imperative shell: a pure function decides who gets a reminder, and the job only loads users and sends.
- Not when: There is no decision to speak of. Code that reads a row and returns it has no core.

### Expand and contract

Add the new shape next to the old one, move everything over, then remove the old one.

- Do: Splits a breaking change into steps that ship on their own. Old and new both work until nothing uses the old one.
- Example: Use expand and contract for this column: add the new one and write to both, copy the old rows and move the reads, then drop the old one.
- Not when: Everything that uses it ships together and can stop for a minute. Then just change it.

### Find a seam

A place where you can change what the code does without editing the code right there.

- Do: Finds or cuts one spot where a real dependency can be swapped for a fake, and changes as little as possible to get it.
- Example: I can't test this without calling the bank. Find a seam where a fake bank can go in, and change nothing else.
- Not when: You can already call the code with plain data. Then just test it.

## Working with agents

### Handoff note

A short note that lets the next session, or the next person, carry on without asking.

- Do: Writes down the goal, what is done, what was tried and failed, what is left, and the exact next step.
- Example: Write a handoff note: goal, what's done, what failed and why, and the next command to run.
- Not when: The work is finished. Then a good commit message is enough.

### Guard the context window

Keep the agent’s limited memory for what matters. Leave bulk out of it.

- Do: Searches instead of reading whole files, sends bulky reading to a helper agent, and keeps only the short answer.
- Example: Guard the context window: don't paste the log here. Search it, and bring back only the lines that matter.
- Not when: The whole text matters, as with a contract or a short file. A summary would lose something.

### Checkpoint

A saved state you can return to, made while things still work.

- Do: Commits after each step that works, with a clear message, so a wrong turn costs one step and not the day.
- Example: Make a checkpoint after each step: run the tests, commit, and only then go on.
- Not when: The change is a few lines. One commit at the end will do.

### Fresh eyes

Have someone who did not do the work look at it.

- Do: Starts a new agent with the work and the goal, but not the conversation, and asks what is wrong or unclear.
- Example: Get fresh eyes on this: a new agent, given only the plan and the goal. Ask what it would question.
- Not when: The question depends on history the newcomer doesn’t have. It will reopen things you settled.

### Human in the loop

A person approves the risky step before the agent takes it.

- Do: Does everything up to the risky step by itself, then stops, shows what it is about to do, and waits for a yes.
- Example: Keep a human in the loop for deletes: show me the list and wait for my yes before you remove anything.
- Not when: The step is safe and easy to undo. If you approve everything, you will stop reading.

### Fan out

Split independent work over several agents that run at the same time.

- Do: Gives each agent one piece and a clear brief, waits for all of them, and puts the results together.
- Example: Fan out: one agent per folder, each returns a list of problems. Then merge the lists and remove repeats.
- Not when: The pieces depend on each other, or touch the same files. You will spend the time saved on merging.

## Popups and messages

### Toast

A small message that comes up by itself after you do something, and leaves by itself.

- Do: Shows one line at the edge of the screen for about 5 seconds and blocks nothing. It can hold one action, usually Undo.
- Example: Use a toast for "Email archived", with Undo. Keep it up for at least 5 seconds, and pause the clock while someone points at it.
- Not when: People must read it or act on it. It will be gone before some of them look.

### Popover

A small panel that opens from a button, stays open, and can hold controls.

- Do: Opens on a click right beside its button, with room for a field or a few choices. The page still works, and a click outside closes it.
- Example: Edit the label in a popover on its button: a name field and 5 colors. Close it on Escape or a click outside, and put focus back on the button.
- Not when: It only needs to say one line, or it needs more room than a small panel has.

## Inputs and controls

### Segmented control

Two to five joined buttons, one always on, that change what you see right away.

- Do: Puts the options side by side in one strip, marks the current one, and changes the view at a tap. There is nothing to send. Labels stay short and the parts equally wide.
- Example: Use a segmented control for Day, Week and Month above the chart. One is always on, and the chart changes at the tap.
- Not when: The labels are long, there are more than about five, or it is an answer in a form. Use a radio group or a select. For separate pages, use links or tabs.

### Combobox

A text field with a list under it that shrinks as you type. You pick one of the matches.

- Do: Filters a long list with each letter, marks the match you are on, and fills the field when you pick. Arrow keys, Enter and Escape work. It says so when nothing matches.
- Example: Make the airport field a combobox: match on city and code, show up to 8 results, and support the arrow keys, Enter and Escape.
- Not when: There are about ten options or fewer. A select or radio group needs no typing. If any text will do, such as a name, use a plain field.

## Visual design

### Squint test

Blur the screen until you can’t read it, and see what still stands out.

- Do: Takes a screenshot, blurs it, and names the first things the eye lands on. If the main action isn’t among them, something louder gets quieter.
- Example: Do a squint test: screenshot the page, blur it by 10 px, and tell me the three things that stand out most. The Donate button should be first.
- Not when: The trouble is in the wording or in one small detail. A blur hides both.

### Design tokens

Named values for color, size and space, kept in one place and used everywhere by name.

- Do: Names each value by its job, such as `--action` or `--danger`, and swaps the raw numbers for the name. A new look is then one edit.
- Example: Move our colors into design tokens, named by job and not by color: action, danger, surface, text. No hex codes outside tokens.css.
- Not when: A page you’ll throw away, or a value used once. A name for every number is more to look up.

## UX and forms

### Visual hierarchy

Size, weight, color and space that show what matters most, then next, then least.

- Do: Picks the one thing to see first and makes everything else quieter. Often it takes emphasis away.
- Example: Fix the visual hierarchy of this page: the delivery date first, then the total, and the rest quieter.
- Not when: Every item matters equally, as in a table people scan. There it should all look the same.

### Information scent

The hints in a link or label that tell people what they will find behind it.

- Do: Renames links and menu items after what is behind them, in words the user would use, and drops labels like Resources.
- Example: Fix the information scent of this menu: name each item after what people find there, using their words.
- Not when: People find the page and get stuck on it. Then the page is the problem, not the way in.

### Progressive disclosure

Show what most people need first. Keep the rest one click away.

- Do: Leaves the common controls in view and moves the rare ones behind a link, a fold or a second screen. Nothing is removed.
- Example: Use progressive disclosure on this form: keep the fields most people fill in, and fold the rest under Advanced.
- Not when: People need most of the options every time. Hiding those only adds clicks.

### Perceived latency

How long a wait feels, which is not the same as how long it is.

- Do: Leaves the real time alone and works on the wait: an instant reaction to the click, honest progress, and useful parts shown early.
- Example: We can't make this call faster. Reduce the perceived latency: react to the click at once and show real progress.
- Not when: The work itself can be made fast. Do that first.

### Skeleton screen

Gray shapes in the layout of the page, shown while the real content loads.

- Do: Replaces the spinner with blocks the size and position of what is coming, then swaps the content in without a jump.
- Example: Show a skeleton screen while the feed loads. Match the real rows, so nothing moves when they arrive.
- Not when: It loads in a blink, or you don’t know what is coming. Gray boxes that flash or lie are worse than nothing.

### Optimistic UI

Show the result of an action right away, before the server confirms it, and undo it if the server says no.

- Do: Updates the screen on the click, sends the request behind it, and puts things back with a message if the request fails.
- Example: Use optimistic UI for the like button. If the request fails, put it back and tell the user.
- Not when: A wrong guess would hurt: payments, bookings, anything that often fails.

### Layout shift

Things on the page jump because something above or beside them loaded late.

- Do: Finds what arrives late, usually images, ads or fonts, and reserves the space before it loads.
- Example: Remove the layout shift on the article page: reserve space for each image and ad before it loads.
- Not when: The page moves because the user opened something. They expect that.

### Empty state

What a screen shows when there is nothing in it yet.

- Do: Treats the blank screen as a screen of its own: says what belongs here, why it is empty, and gives one way to start.
- Example: Design the empty state for the projects page: say what a project is and give one button to create the first.
- Not when: The content exists and is still loading. Show that it is on its way.

### Undo over confirm

Let people take an action back, instead of asking if they are sure.

- Do: Does the action at once, keeps the old state for a while, and shows an Undo button in place of the warning box.
- Example: Undo over confirm for deleting files: delete at once, show Undo for 10 seconds, and keep the file until then.
- Not when: It can’t be taken back, like sending money. Then ask first, and ask once.

### Diegetic UI

Interface that is part of the game’s world, so the character can see it too.

- Do: Moves readings off the overlay and onto things in the scene: ammo on the gun, health on the suit, a map in the hand.
- Example: Make the ammo count diegetic UI: show it on the gun itself, and take it off the overlay.
- Not when: Players must read it in a split second. A plain overlay is quicker than a gauge on a wrist.

### Actionable error message

An error that says what went wrong and what to do next, in words the person knows.

- Do: Replaces codes and “Something went wrong” with the cause and the way out, and a button for it where one exists. Keeps what the person typed.
- Example: Write an actionable error message for each way the upload can fail: what happened, what to do next, and no bare codes.
- Not when: The reason would help an attacker. “Wrong email or password” is vague on purpose.

## Motion

### Easing

Motion that speeds up and slows down, instead of moving at one speed.

- Do: Swaps the constant speed for a curve. Things arriving start fast and settle. Things leaving start slowly and speed away.
- Example: Add easing to the panel: fast at first, slowing as it arrives, 200 ms in total.
- Not when: The motion shows steady progress or turns forever, like a loading bar or a spinner. Constant speed is right there.

### Stagger

Start a group of animations one after another, a few milliseconds apart.

- Do: Gives each item a small extra delay, so the group comes in as a wave, and caps the total time.
- Example: Stagger the cards: start each one 30 ms after the last, and finish the whole group within 300 ms.
- Not when: The list is long, or people open it all day. By the third time they are only waiting.

## Scroll and gestures

### Scroll snap

A scrolling row that always comes to rest with an item lined up, never between two.

- Do: Uses CSS to give the row resting places, one for each card. The browser still does the scrolling, so it feels native.
- Example: Use CSS scroll snap on the trips row: snap to the center of each card, and let the next card peek in by 24 px.
- Not when: Items are taller or wider than the screen, or people read on through long text. Snapping would pull them away from what they are reading.

## Accessibility

### Minimum target size

Everything you tap has a smallest allowed size, with space around it.

- Do: Gives every control at least 24 by 24 CSS pixels, and 44 by 44 where a thumb does the work. The icon can stay small if the area around it counts too.
- Example: Set a minimum target size of 44 by 44 pixels on the player controls, and list every control that is under it today.
- Not when: It’s a link inside a sentence. The guideline leaves those out, and padding would push the lines apart.

### Keep the focus ring

The outline that shows which control the keyboard is on.

- Do: Gives every control a clear outline when the keyboard reaches it. With :focus-visible, clicking a button with a mouse doesn’t draw one.
- Example: Keep the focus ring: 2 pixels thick, at least 3 to 1 contrast, on every control. Tab through checkout and screenshot each stop.
- Not when: The thing can’t be used, such as plain text. Making it a stop with an outline only adds steps.

## Reliability

### Circuit breaker

After enough failures, stop calling the broken service for a while, then try it once before trusting it again.

- Do: Counts recent failures. Past a limit, calls fail at once without being sent. After a pause, a trial call goes through, and if it works, calls resume.
- Example: Put a circuit breaker on the tax API: after 5 failures in a row, fail at once for 30 seconds, then try one call.
- Not when: The failure is a rare one-off. A retry is enough.

### N+1 query

One query to get a list, then one more for every item in it.

- Do: Names the pattern, so the agent swaps the loop of queries for one join or one batched query.
- Example: This page has an N+1 query. Load the authors in one go, and show me the query count before and after.
- Not when: The list is always tiny, or the extra data is rarely needed. Loading it all could cost more.

### Canary release

Give a new version to a few users first, watch it, then widen it or roll it back.

- Do: Sends a small share of traffic to the new version, compares its errors with the old one’s, and stops if they rise.
- Example: Ship it as a canary release: 5% of traffic for an hour, and roll back if errors go above the old version's.
- Not when: Old and new can’t run side by side, or there are too few users for a small share to show anything.

### Graceful degradation

When one part fails, the rest keeps working with a little less.

- Do: Decides what each page can live without, and gives it a plain fallback for when that part is down.
- Example: Add graceful degradation to the product page: if reviews are down, show the product without them.
- Not when: Being wrong is worse than being down. A payment should not guess.

### Exponential backoff with jitter

After each failure, wait longer before trying again, with some randomness so callers don’t all return at once.

- Do: Doubles the longest wait after each failed try, up to a cap, picks a random time within it, and gives up after a set number.
- Example: Retry with exponential backoff and jitter: start at 200 ms, cap at 10 seconds, stop after 5 tries.
- Not when: Trying again won’t help, as with a wrong password. Or a repeat would do harm, so make it idempotent first.

### Liveness

Something good eventually happens, such as every request getting an answer. Its partner, safety, says nothing bad ever happens.

- Do: Makes the agent show that work can’t be stuck forever, as well as that it never goes wrong.
- Example: Check safety and liveness for this queue: no job runs twice, and every job eventually runs, even if a worker crashes.
- Not when: You need it within a set time. Eventually could be next week, so ask for a deadline.

### Backpressure

When work arrives faster than it can be done, the slow side makes the fast side slow down.

- Do: Puts a limit on the waiting work. When it is full, the sender has to wait, or is told to come back later. Memory stops growing.
- Example: Add backpressure: at most 100 jobs waiting. When it's full, stop reading new files until there is room.
- Not when: The sender can’t slow down, like a live sensor. Then decide what to drop.

### Linearizable

Each operation seems to happen at one instant between its start and end, so once a write returns, no later read misses it.

- Do: Makes the agent say which reads may be stale, and use a database or a read mode that promises they are not.
- Example: Reads of a key's status must be linearizable: once a revoke returns, every later check, on any server, must see it.
- Not when: A slightly old answer is fine, like a view count. This costs speed, and some uptime when the network splits.

### Deadlock freedom

No group of workers can end up all waiting for each other, with none able to go on.

- Do: Looks for circles of waiting and breaks them, usually by taking locks in the same order everywhere.
- Example: Show deadlock freedom for transfers: list the locks each path takes, in order, and show that no circle is possible.
- Not when: Nothing ever holds one thing while it waits for another. Then no circle can form.

## Prompts and context

### Few-shot examples

Show the model a few finished examples of the task. Don’t only describe it.

- Do: Puts three to five pairs of input and output in the prompt, chosen to cover an odd case or two, so the model copies the pattern.
- Example: Add few-shot examples to the tagging prompt: four real tickets with the tags I gave them, one of them an odd case. Then rerun the 20 test tickets.
- Not when: The instruction works without them. Examples cost tokens on every call, and the model copies their quirks as well as the point.

### Structured outputs

Make the model’s answer fit a schema, so that code can read it every time.

- Do: Sends a schema with the request, so the reply has the fields, types and allowed values you named. Handles a refusal or a cut-off reply on its own path.
- Example: Use structured outputs for the invoice reader: supplier, date, total in cents, currency from a fixed list. No regex on the reply. Handle a refusal and a cut-off reply.
- Not when: A person reads the answer. And remember that only the shape is promised. The facts in it can still be wrong.

## Evals

### Error analysis

Read real outputs, note what is wrong with each, and count the kinds before you fix any.

- Do: Takes a sample of real conversations, writes one note on each, groups the notes into kinds of failure, and sorts them by how often they happen.
- Example: Do error analysis first: pull 100 real conversations. I note what is wrong in each, then you group my notes and count them. No prompt changes until we have the table.
- Not when: You know the failure and can repeat it. Then fix it.

### Golden set

A fixed set of real inputs with answers you have agreed are right.

- Do: Collects cases from real use, odd ones included, writes down the right answer to each, and scores every change of prompt or model on the same list.
- Example: Build a golden set from real use: 50 receipts with the right shop, date and total, checked by me. Run it on each prompt change and list which ones broke.
- Not when: There is no single right answer, as with a poem. Compare two versions side by side.

## Search and RAG

### Grounding with citations

Tie each claim to a passage from your own documents, and show which one.

- Do: Gives the model the passages, asks for a source with each claim, and has code check that the quoted words are really there. Readers can open the page.
- Example: Add grounding with citations: one source for each claim, taken from the passages we found. Drop any claim whose quote isn't in the text, and link the rest to the page.
- Not when: The task is to make something up, like a slogan. There is no document to be true to.

### Let it abstain

Give the model a clear way to say that it doesn’t know, and make that better than a guess.

- Do: Tells the model when to decline and what to say, offers a next step such as a person, and adds questions without an answer to the tests.
- Example: Let it abstain: if the passages don't answer the question, say so and link to a person. Test 15 questions with no answer, and check that it still answers the other 40.
- Not when: A rough guess is welcome, as when you want ideas. Pushed too far, it also declines what it could answer.

## Building agents

### Least privilege

Give the agent only the access that this job needs.

- Do: Uses a separate login for each agent, read-only unless it must write, limited to the tables, folders and actions it needs and to what its user may see.
- Example: Apply least privilege to the report agent: its own read-only login, three tables, no delete, and only the rows this user may see. Show me what gets refused.
- Not when: You are trying things out on made-up data that you can rebuild in a minute.

### Prompt injection

Text that a model reads, such as a web page or an email, holds an order, and the model obeys it.

- Do: Treats fetched text as untrusted, keeps it away from powerful tools, has a person approve risky steps, and tests with planted orders. No wording stops it for sure.
- Example: Check the mail agent for prompt injection: send it emails with hidden orders and show me which ones it followed. After it reads a stranger's text, it may send nothing without my yes.
- Not when: The model only reads text that your own team wrote. Look at your own instructions first.

## Game feel

### Coyote time

A short grace period: the jump still works for a moment after you run off the ledge.

- Do: Starts a timer of about a tenth of a second when the ground is gone, and accepts a jump until it runs out.
- Example: Add coyote time: the jump should still work for 0.1 seconds after leaving a ledge. Once only.
- Not when: Exact timing is the point of the game, or players keep doing it on purpose to cross gaps.

### Input buffering

Remember a press that came a moment too early, and use it as soon as it can work.

- Do: Stores the press with a short expiry. When the player lands or the app is free, it runs the stored press once.
- Example: Add input buffering for the jump: remember a press for 0.12 seconds before landing, and use it once.
- Not when: Acting late would surprise people. A saved tap on Buy or Delete should not go off by itself.

### Juice

Lots of small reactions to what the player does: movement, sound, particles, a bounce.

- Do: Adds feedback of several kinds to an action that works but feels dead. The rules stay the same.
- Example: Add juice to clearing a row: a pop, a sound that rises with each row, and the score counting up.
- Not when: The action itself isn’t fun or doesn’t work yet. Effects will hide that for about a day.

### Telegraph it

Show clearly that something is about to happen, early enough for people to react.

- Do: Puts a readable warning before the event, such as a raised arm, a glow or a sound, and leaves time to respond.
- Example: Telegraph the slam: raise both arms for half a second and mark where it will land.
- Not when: The surprise is the point, and it costs the player nothing.

### Hitstop

Freeze the action for a few frames when a hit lands, so it feels solid.

- Do: Pauses the attacker and the target for 50 to 100 ms at contact, then lets the motion carry on. The rest of the game keeps running.
- Example: Add hitstop to heavy attacks: freeze both fighters for 80 ms on contact. Don't freeze the UI.
- Not when: Hits land many times a second. The game would stutter.

### Impact frame

One or two frames of stark, simplified art at the moment of a hit.

- Do: Swaps the picture at contact for flat black and white or two strong colors, for a frame or two, then returns to normal.
- Example: Add an impact frame to the final blow: two frames, black and white, only the two silhouettes.
- Not when: Hits come often. Repeated flashes are tiring, and can trigger seizures in some people.

## Game design

### Core loop

The few things a player does over and over, each one leading back to the first.

- Do: Names the three or four actions that repeat, builds only those, and makes what you earn at the end change how you start.
- Example: Build the core loop first: chop, sell, buy a better axe, chop faster. Gray boxes only. One lap should take about 60 seconds.
- Not when: The game is a story you go through once. There, what happens next matters more than what repeats.
