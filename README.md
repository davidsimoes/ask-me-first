# Ask Me First

**Claude asks you only what is yours to decide, in a real question box. Everything else it looks up, or states as an assumption and gets on with.**

A skill for [Claude Code](https://claude.com/claude-code).

```
/plugin marketplace add davidsimoes/ask-me-first
```

```
/plugin install ask-me-first@ask-me-first
```

## Why

An AI that works for you fails in two opposite ways. It guesses at something only you could decide, and you find out an hour later. Or it asks about everything, and each question costs you attention you did not want to spend.

The questions that matter also get lost. "Should I keep the old API?" sits in paragraph three of a long reply, you skim past it, and the work goes on without your answer.

I work with Claude all day, often switching in from something else. What I need is short: what does it need from me right now, and nothing more.

## What happens

Ask Me First sorts every open point into one of four kinds:

- **Yours to decide**: a request with two readings, two approaches that are expensive to undo, or anything that sends, publishes, deploys, spends, deletes or promises something to someone. Claude asks, with a real question box: up to four questions, one decision each, two to four options, its recommendation first.
- **A fact**: Claude looks it up (reads the file, runs the command) instead of asking you.
- **A cheap guess**: Claude writes "Assumption: X. Say if you want Y." and carries on.
- **Obvious**: dropped.

It fires when you say so (`/ask-me-first`, "check with me first", "any doubts?", "what are you assuming?"), and Claude fires it on itself before a step it cannot take back.

When you call it yourself, it starts with a short briefing even if there is nothing to ask: where things stand, what it needs from you, what it is assuming. That is the moment you come back to a task and need to catch up.

## The rules it keeps

- **Facts are not questions.** If reading a file answers it, Claude reads the file.
- **No "should I proceed?"** A question with only one sensible answer is not asked.
- **Ask before, not after.** For anything that cannot be taken back, the question comes before the action.
- **Answered once, settled.** Your answer holds for the rest of the task; Claude does not ask again.
- **Your "Other" wins.** If you write your own answer, it beats Claude's recommendation.

## What it needs

- Claude Code (it uses the built-in `AskUserQuestion` tool).

## What it does not do

- It does not stop Claude from acting. It is an instruction Claude follows, not a lock. For a hard stop on dangerous commands, use Claude Code's permission settings.
- It does not know what you already decided in another conversation. Tell Claude, or keep decisions in a file it reads.

## Tests

`skills/ask-me-first/tests/trigger-evals.json` holds 20 prompts, 10 that should start the skill and 10 near-misses that should not. Run them with the skill-creator plugin's trigger evaluation.

## License

MIT.
