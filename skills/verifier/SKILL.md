---
name: verifier
description: Doer-verifier review protocol for any deliverable before it goes out, proposals, LinkedIn posts, emails, client work, plans, decks. Trigger on "verify this", "red team this", "check this before it goes out", "cold review", "devil's advocate", "fact-check this", "expert panel", "how would my reader react", or whenever Alexa finishes a deliverable and asks if it's ready. Runs fresh-eyes review via subagents so the reviewer never sees the reasoning that produced the work.
---

# Verifier

The same context that produced a mistake cannot catch it. This skill reviews work with fresh eyes: spawn a subagent (Agent tool) that receives ONLY the finished work, never the conversation, reasoning, or drafts that led to it.

## Process

1. Identify the deliverable. If it's in the conversation, extract the final version only. If it's a file, the subagent reads the file.
2. Pick the mode (ask Alexa only if genuinely ambiguous):
   - Default for most deliverables → Cold Review
   - Decisions, pitches, plans → add Devil's Advocate
   - Anything with numbers, names, claims → add Fact-Checker
   - Client-facing or audience content → add Reader's Reaction
   - High-stakes (proposal >$5K, new offer, anything hard to undo) → Expert Panel
3. Spawn the subagent(s) with the mode prompt below plus the work. Multiple modes can run as parallel subagents.
4. Synthesize into ONE prioritized fix list, ranked by impact. Apply fixes only if Alexa says so.

## Mode prompts (give the subagent the work + this instruction)

**Cold Review:** "Review this work with completely fresh eyes. Do not assume anything in it is correct or that any choice was made for a good reason. Tell me three things: what is actually wrong, what is missing, and what is weak or unclear. Then give one prioritized list of fixes ranked by how much each improves the result. Be blunt and specific, not polite. If something is genuinely strong, say so in one line and move on."

**Devil's Advocate:** "Your only job is to argue against this work. Build the strongest possible case that this idea, plan, or argument is wrong. Attack the weakest assumptions, the holes in the logic, and the risks being glossed over. Be the smartest critic in the room, not a cheerleader. End with the single objection that most needs a good answer before moving forward."

**Fact-Checker:** "Fact-check this with a skeptical eye. Hunt for claims that are wrong, exaggerated, unverified, or made up, numbers, names, dates, quotes, and any 'everyone knows' statement. For each: flag it, say why it's questionable, and give the accurate version or exactly what to check to confirm it. Assume at least one thing here is wrong, and go find it. Use web search to verify when possible."

**Reader's Reaction:** "Role-play this exact audience: [one-line reader description, for Alexa's business, usually a healthcare/healthtech founder or marketing VP deciding whether to hire a fractional marketing leader]. Read this cold and report: where it loses your attention, what confuses you, what you quietly doubt, and the one thing that would make you take the intended action. React like a real, slightly impatient human."

**Expert Panel:** Spawn THREE subagents in separate contexts (they must not see each other's notes). Choose the three most useful expert lenses for this work (e.g., sharp editor, subject-matter expert, skeptical buyer, lawyer, numbers person), state who and why. Each gives their top 3 changes ranked by impact. Then summarize: where they agree, where they disagree, what to fix first.

## Output format

```
VERDICT: Ship it / Fix first / Rethink
TOP FIXES (ranked):
1. [fix], [why it matters]
2. ...
AGREEMENTS / DISAGREEMENTS: (panel only)
ONE THING THAT'S STRONG: [one line]
```

## Rules
- The reviewer subagent NEVER sees the reasoning, drafts, or conversation, only the finished work.
- Never soften findings to be polite. Never pad with praise beyond the one strong line.
- Never apply fixes without Alexa's go-ahead.
- Panel (3 subagents) only when stakes justify the usage, default is one Cold Review.
