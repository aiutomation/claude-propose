---
name: propose
description: Propose 2–5 genuinely different implementation directions (sized to the actual decision space — never pad or truncate to hit a number) with explicit tradeoffs BEFORE writing code — then record the chosen one as a lightweight Architecture Decision Record (ADR). Use PROACTIVELY whenever starting a non-trivial fix, edit, refactor, or new feature (including mid-session pivots like "now let's also add X on top"), or when the user says "what are my options", "compare approaches", "tradeoffs", "propose directions", or "/propose". This skill turns each implementation decision into an architecture lesson. Do NOT trigger for trivial edits (typos, one-liners, renames, config tweaks) or when the user says "quick", "just", "only", or has already explicitly specified the approach.
---

# Propose (2–5 Approaches)

Implements the **"Design It Twice" principle** (from John Ousterhout's *A Philosophy of Software Design*): the first design that comes to mind is rarely the best, and comparing alternatives is how you learn WHY a design is good. The number of alternatives follows the decision, not a quota.

## Purpose

Every non-trivial implementation decision is a teaching moment. Never silently pick an approach — surface the decision, name the principles at play, and let the user choose.

## When to fire (checklist)

Fire when ALL are true:

- [ ] The task involves writing/editing code (feature, fix, refactor, "feature on top of a feature")
- [ ] There are ≥2 plausibly different ways to do it (different libraries, patterns, layers, or data flows)
- [ ] The choice has consequences the user would care about (maintainability, performance, coupling, dependency count, time-to-ship)

Do NOT fire when:

- Trivial mechanical change (typo, rename, formatting, version bump, one-line guard)
- User said "quick" / "just" / "only" (escape hatch)
- User already dictated the approach ("use Zustand for this") — then just explain the tradeoffs of THEIR choice briefly and proceed
- You already fired for this same decision earlier in the session (don't re-litigate)

## The flow

### Step 1 — Name the decision

One sentence: "The decision here is: **how should X talk to Y / where should this state live / build vs library for Z**."

### Step 2 — Generate 2–5 genuinely different approaches

**Size the count to the decision space — never pad, never truncate:**

| Count | When |
|-------|------|
| **2** | Genuinely binary decision (build vs library, sync vs async, client vs server) — inventing a 3rd would be a strawman |
| **3** | Default — most decisions have a simple/idiomatic/robust spread |
| **4–5** | Wide solution space (state management, data-sync strategy, queue architecture) where distinct families of solutions genuinely exist |

The test: every option must change the tradeoff table in at least one row. If two options score the same everywhere, merge them. If a real family of solutions is missing, add it — even if that makes 5.

**No strawmen.** Each option must be something a competent team could legitimately ship. Force diversity by varying along these axes (pick the 2–3 axes most relevant to the task):

| Axis | Pole A | Pole B |
|------|--------|--------|
| Simplicity | Minimal/inline, fewest moving parts | Abstracted/extensible, ready for change |
| Dependencies | Build it yourself (zero deps) | Adopt a library (battle-tested, +bundle/+lock-in) |
| Time horizon | Ship today, refactor later | Slower now, cheaper to change later |
| Coupling | Local change, duplicated logic | Shared abstraction, blast radius on change |
| Where work happens | Client / caller | Server / callee / database |
| Data flow | Push (events, webhooks) | Pull (polling, queries) |

A good default trio: **(1) the simplest thing that works, (2) the idiomatic/standard-practice way, (3) the robust/scalable way.**

### Step 3 — Present with AskUserQuestion

Use `AskUserQuestion` with ONE question. **The tool caps at 4 options** — so:

- 2–4 approaches → one option each
- 5 approaches → put the 4 strongest in the picker; the 5th lives in the tradeoff table and is selectable via the automatic "Other" slot (say so explicitly: "Option E is in the table — pick Other to choose it")

Each option gets:

- **label**: short name of the approach (e.g. "Inline polling", "Event-driven", "Library: react-query")
- **description**: 1–2 sentence tradeoff summary
- **preview**: a compact code sketch OR ASCII flow diagram showing the shape of the change

Before the question, print the comparison as **ONE markdown table — always table form, never anything else.** Dimensions are ROWS, approaches are COLUMNS (one column per approach, however many there are). Every dimension you compare on lives as a row in this single table:

| | Approach A | Approach B | Approach C | … |
|---|---|---|---|---|
| Where it lives | … | … | … | … |
| Triggers on | … | … | … | … |
| Blocks the action? | … | … | … | … |
| Effort | … | … | … | … |
| New deps | … | … | … | … |
| Maintainability | … | … | … | … |
| Performance | … | … | … | … |
| When it wins | … | … | … | … |

**Never** present the comparison as per-dimension blocks — i.e. repeating `A. … B. … C. … D. …` under each dimension heading, separated by rules. That form forces the reader to reassemble each option across scattered blocks. One table, read a column top-to-bottom to see a whole approach, read a row across to compare one dimension. Pick whichever dimension rows actually matter for THIS decision; drop rows that don't apply.

And a **learning note per approach**: name the architecture principle/pattern it embodies, with a one-line gloss. Examples:

- "Approach B is the **Strategy pattern** (swap algorithms behind one interface) — you pay an abstraction now to avoid `if/else` sprawl later."
- "Approach A accepts **coupling** (modules knowing each other's internals) to ship faster — fine until a 3rd consumer appears, then it's tech debt."
- "Approach C is **event-driven** (producers don't know consumers) — decoupled, but you lose the easy stack-trace; debugging becomes log-archaeology."

You MAY mark one option "(Recommended)" — first in the list — but the recommendation must come with the WHY.

### Step 4 — Implement the chosen approach

Proceed per the user's pick. Explain the change as you make it: WHAT changed and where, WHY, HOW it works, and the TRADE-OFFS you accepted.

### Step 5 — Record the decision (ADR)

After implementing, write a **lightweight ADR** — do this by default, skip only if the user declines or the decision was tiny:

1. **Per-repo record**: `docs/decisions/NNNN-<slug>.md` in the current repo (create `docs/decisions/` if missing; NNNN = next number, zero-padded):

```markdown
# NNNN — <Decision title>

- **Date:** YYYY-MM-DD
- **Status:** accepted
- **Repo/area:** <repo> / <subsystem or file>

## Context
<2–3 sentences: what problem forced a decision>

## Options considered
<one numbered line per approach actually proposed (2–5)>
1. **<Approach A>** — <one-line tradeoff>
2. **<Approach B>** — <one-line tradeoff>
3. …

## Decision
Chose **<X>** because <the user's reason / the decisive tradeoff>.

## Consequences
- <what gets easier>
- <what gets harder / debt accepted>
- **Principle learned:** <the named pattern/principle this decision teaches>
```

2. **Global index (optional)**: if you keep a cross-repo decision log at `~/.claude/decisions-index.md`, append ONE line under the current year-month heading (create the heading if missing):

```markdown
- YYYY-MM-DD · **<repo>** · [<Decision title>](<path to ADR file>) — chose <X> over <Y>, <Z> · principle: <name>
```

Keep entries one line, scannable, newest under the most recent month heading at the top. Skip this step entirely if no such index exists — the per-repo ADR is the source of truth.

## Anti-patterns

- ❌ Padding to hit a number — a binary decision gets 2 options, not 2 + a filler ("rewrite everything in Rust")
- ❌ Truncating to 3 when a 4th real family of solutions exists — the range is 2–5, use it
- ❌ Tradeoff tables where one column wins every row — if so, the decision is fake; just proceed and say why
- ❌ Re-asking after the user picked ("are you sure?")
- ❌ Firing on every 3-line change — this skill is for *decisions*, not edits
- ❌ Generic principles ("separation of concerns") with no tie to the actual code at hand
- ❌ Comparing as per-dimension blocks (each dimension repeating `A. … B. … C. …` separated by rules) — ALWAYS one table, dimensions as rows, approaches as columns
