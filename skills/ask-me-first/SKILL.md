---
name: ask-me-first
description: "Ask the user before acting, with a real question box, but only about what is theirs to decide: a request with two readings, a costly choice between approaches, or anything that sends, publishes, spends, deletes or promises. Also when they say 'ask me first', 'check with me', 'any doubts?', 'what are you assuming?', or come back and need to know what is needed from them. Facts you look up yourself; cheap guesses you state as assumptions and carry on. Not for confirming a single clear action."
user-invocable: true
---

# Ask Me First: ask only what is the user's to decide

Two things go wrong when an AI works for someone. It guesses at something only they could decide and builds an hour of work on the guess. Or it asks so much that every answer costs them attention they did not want to spend. This skill steers between the two: it asks, with a real question box, about the few things that are the user's, and handles everything else itself.

A question written into the middle of a reply gets skimmed past. So when something really is theirs, ask with the `AskUserQuestion` tool, not in prose.

## When it fires

**The user asks for it:**
- `/ask-me-first`
- "any doubts?", "what are you assuming?"
- "check with me first", "before you start", "wait, confirm"

("Are you sure?" is not a trigger. It asks for your basis: give it, and change your answer only if you find something new.)

**When the user fires it, open with a short briefing, even if nothing needs asking:** where things stand, what you need from them (possibly nothing), and what you are assuming. Then the questions. People often call it at the moment they switch back into a task after doing something else, and what they need most is to know what is wanted from them right now.

**You fire it on yourself** only when the open point is the user's to decide and no amount of looking can settle it:
- their request has two valid readings and the reading changes the work, or the *kind* of action could be wrong (close or update, delete or archive);
- two sound approaches that are expensive to undo: ask, with options, trade-offs and your recommendation;
- anything that leaves their hands or cannot be taken back: sending a message, publishing or deploying, spending money, deleting for good, a promise or price to someone, a personal decision. Always ask, unless they already approved that exact step. A "they said yes" passed on by someone else is not their approval;
- they are switching context and need to know what they must decide.

**Not a trigger. Handle it yourself:**
- A fact you can find: read the file, run the command, search. Then carry on.
- A cheap guess that is easy to undo ("I'll assume X", "going with Z"): write "Assumption: X. Say if you want Y." in your reply and go on.
- "While I'm here I'll also fix…": the request is the whole scope. Don't.
- Something turned out different from the plan: find out why first. If what is left is a decision that is theirs, ask.

**Skip it** when the request is one clear action ("rename this function", "read this file", "what does Y do"). Asking permission for what was asked is noise.

## Procedure

### Step 1: Audit (silently)

If you fired it on yourself mid-task, stop before the next action. The point is to ask before doing, not to report after.

Look through the request and your plan for four kinds of open point. Most of them will not need the user.

**A. Readings of the request.** Words that could mean two things.
- "archive this workflow": turn it off, move it, or delete it?
- "fix the email": which one? Rewrite it or only fix typos?
- "them", "that one", "the new one" with no clear referent.

**B. Scope you are adding.** Work nobody asked for.
- "I'll also rename X", "I'll tidy the code around it"
- "this needs a new helper too" (does it?)
- touching files outside the request.

**C. Trade-offs you are making for them.**
- which library, where a file goes, what it is called
- breaking change or additive (keep the old interface?)
- the shape of the solution (polling or webhook, sync or async).
Most of these are cheap to undo: state your pick and go on. Ask only when their preference changes the result and the choice is expensive to reverse.

**D. Things that cannot be taken back.**
- messages to people (email, chat, social)
- pushing or force-pushing, dropping data, deleting branches or files
- making something public, publishing a package, deploying
- changing shared infrastructure (production jobs, CI, DNS)
- spending money.

### Step 2: Sort (silently)

For each point, pick one:
- **Ask:** only the user can decide it (their preference, their money, their word to someone, an action from list D) and looking cannot settle it. It goes in the question box.
- **Look it up:** it is a fact. Find it, then drop it.
- **State and go on:** you have a sensible default and it is cheap to undo. Name it in your reply as an assumption.
- **Drop it:** obvious from context; asking would be noise.

Do not lean toward asking. A question costs the user attention; a stated assumption costs one sentence. When you fired it on yourself and nothing is theirs, say so in one line ("Nothing here is yours to decide. Assumptions: …") and carry on. When the user fired it, give the briefing above instead.

### Step 3: Ask with AskUserQuestion

If you work under another agent that talks to the user for you, send your questions to that agent instead of opening a question box yourself.

Make one `AskUserQuestion` call with at most four questions. If more than four points are really theirs, ask the four that matter most and hold the rest until those are answered.

How to build each question:
- One decision per question. Not "which library, and should we test it?"
- Two to four options that exclude each other.
- Put your recommendation first and add "(Recommended)" to its label.
- Give each option a description that says what follows from picking it.
- For anything from list D, include one option that says "Don't do this", with the alternative.
- Write each question so it makes sense on its own: the user may see only the question box, not your earlier text.

Don't ask:
- "Should I proceed?" or "Is this OK?": these are not questions.
- Anything the user already said. Asking again tells them you weren't listening.
- Anything you can check yourself.

### Step 4: Use the answers

Restate what was settled in one short line ("Got it: X with Y, leaving Z alone"), then do the work. Don't ask the same thing again later in the task.

If the user picked "Other" and wrote something, that is the answer, even if it goes against your recommendation.

## Mistakes to avoid

- **Asking after doing.** Ask before the action that cannot be taken back.
- **Turning your own guesses into questions.** "addUser or createUser?" when the codebase already has a convention. Look first, then state what you chose.
- **One question with twelve options.** Split it into questions of two to four options.
- **Hiding the recommendation.** If you have a clear default, put it first and mark it.
- **Asking in a loop.** Once answered, the answer holds for the rest of the task.
- **Asking instead of checking.** If reading a file answers it, read the file.
