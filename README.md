# propose

Claude Code is fast enough that it will happily pick an approach and start writing before you've seen the fork in the road. This plugin inserts that fork back in. Before it writes non-trivial code, Claude stops and lays out 2 to 5 genuinely different ways to build the thing, as one tradeoff table, names the architecture principle each one embodies, and waits for you to choose. After you pick, it records the decision as a short ADR so you can see later why the code looks the way it does.

It is built on a simple idea from John Ousterhout's *A Philosophy of Software Design*: **design it twice**. The first design that comes to mind is rarely the best one, and the fastest way to understand why a design is good is to hold it next to the ones you didn't pick.

## Why this exists

I build most of my code with an AI assistant, and for a while I noticed I was learning almost nothing while doing it. The assistant would choose a state manager, a data-fetching pattern, a place to put a piece of logic, and I'd approve it because it worked. Six months in I could ship features but I couldn't tell you why any of the architectural calls had been made, because I was never in the room when they were made.

The problem wasn't the code. It was that the decision happened silently. So I wrote a skill that refuses to let the decision stay silent: surface the options, force a real tradeoff table, tie each option to a named principle, and make me pick. The ADR at the end means the reasoning survives past the session. It turned my code review from "does this run" into "would I have chosen this," which is the question that actually teaches you architecture.

## Install

```
/plugin marketplace add aiutomation/claude-propose
/plugin install propose@propose
```

No API key, no network call, no npm package. It is one skill file.

You can also get it alongside the rest of the toolkit:

```
/plugin marketplace add aiutomation/claude-code-toolkit
/plugin install propose@claude-code-toolkit
```

## What you get

When a coding task has a real decision inside it, Claude runs five steps instead of jumping to code.

1. **Names the decision** in one sentence, so you both know what is actually being decided ("where should this state live," "build vs library for retries").
2. **Generates 2 to 5 approaches**, sized to the decision. A genuinely binary choice gets 2. Most get 3: the simplest thing that works, the idiomatic way, the robust way. A wide space like data-sync strategy can get 5. No padding to hit a number, no strawman options nobody would ship.
3. **Shows one comparison table** with the dimensions as rows and the approaches as columns, so you read a column top to bottom to understand one approach and a row across to compare on one axis.
4. **Names the principle** behind each option, with a one-line gloss. Strategy pattern, coupling, event-driven, and so on, always tied to the code in front of you, never as a vocabulary lesson.
5. **Records an ADR** after you pick, at `docs/decisions/NNNN-<slug>.md`, capturing the options considered, the choice, and the consequence you accepted.

## The one rule about the table

Every option has to change at least one row of the tradeoff table. If two approaches score the same on every dimension, they are the same approach with different names, and one gets merged out. If a column wins every single row, the decision is fake and Claude is told to just proceed and say so, rather than stage a debate with a foregone conclusion.

That rule is doing more work than it looks. It kills the most common failure of "here are your options" output, which is three variations of one idea dressed up to look like a choice.

## When it fires, and when it stays out of the way

It fires on decisions, not edits. A feature, a refactor, a "let's also add X on top of Y" mid-session pivot: those get the treatment. A typo, a rename, a one-line guard, a version bump: those do not. And if you say "quick" or "just" or "only," or you've already told it which approach to use, it drops the ceremony and gets on with it. You should never feel like the tool is making you sit through a slideshow to change a variable name.

## License

MIT. Do what you like with it.
