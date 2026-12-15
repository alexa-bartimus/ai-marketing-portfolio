# The Content Engine

**A daily content loop: Slack voice notes in, voice-checked LinkedIn posts, carousels and newsletter editions out. 14 Claude Code skills, an Obsidian vault as the content graph, and a five-minute approval at the end.**

`Claude Code skills` `Obsidian` `Slack` `Beehiiv` `LinkedIn` `Reddit via Apify` `Notion`

---

## The problem

Consistent thought leadership is the cheapest pipeline a fractional leader has, and the first thing to die when client work gets busy. Generic AI content makes it worse: it sounds like everyone else and damages the brand it's meant to build.

## The weekly rhythm

| Day | Pillar |
| --- | --- |
| Mon | A Dash of Strategy |
| Tue | A Dash of Marketing |
| Wed | A Dash of Digital |
| Thu | A Dash of AI |
| Fri | The Morning Fractional |

Post formats rotate (Index, Statement, Dossier) and never repeat two days running.

## The loop

```mermaid
flowchart LR
    I["⟳ 7:33 AM daily-capture<br/>#content-yap + #brain posts → ideas"] --> G["Sage grounds on the<br/>content graph (Obsidian)"]
    R["⟳ 7:00 AM Radar 📡<br/>Reddit questions scored for buyer fit"] --> G
    G --> D["Draft: post + 5-slide carousel<br/>+ newsletter section"]
    D --> V{"Voice validation<br/>banned words? em-dashes?<br/>hashtags? AI tells?"}
    V -- fixable --> D
    V -- unfixable --> F["⛔ Flag the snag"]
    V -- clean --> A["✋ #approvals<br/>~5 min yes/no"]
    A --> P["I publish"]
    P --> H["⟳ Sundays content-insight-harvester<br/>logs what worked"]
    H --> G
```

## The pieces

→ **Daily capture.** I dump half-formed thoughts into two Slack channels all day. Each morning they become a ranked idea list.
→ **Radar 📡.** Reads Reddit for questions healthcare founders, lean marketing teams and AI-curious marketers are asking, scores each for buyer fit, maps it to a pillar and an offer, and posts a ranked "make this" list. It never posts, comments or votes. Hard cost cap: $0.60 per run.
→ **The writer skills.** LinkedIn copywriter, carousel builder, newsletter writer, all loaded with my voice rules and ICP.
→ **Voice validation.** Every draft runs through a check for banned phrases, jargon nouns, em-dashes and AI tells, then through my **Humanizer** skill (US English, anti-slop).
→ **Slide 1 rule.** The first carousel slide must stand alone as a screenshot, because that's how most people see it.
→ **Content Taste gate (in progress).** A coach-mode skill that asks two questions before anything ships: would the ICP forward this? and could only I have written it? Verdicts: Kill, Rework, Spar, Ship.
→ **Insight harvester.** Sundays, it pulls what performed into a Notion database so next week's drafts start from evidence.

## The brand wall

I run two brands: a fractional practice for B2B healthcare buyers, and an education community for marketers and founders. The engine enforces a hard wall: separate voice files, separate lanes, no cross-selling. A draft that routes an education reader to a retainer gets regenerated automatically.

## What I learned

→ **Teach, don't summarize.** The prompt that changed the output most: "What would Alexa teach her ICP about this headline?" Write from the answer.
→ **Voice is a file, not a vibe.** A written voice-rules doc plus a banned list beats any amount of "write like me" prompting.
→ **Every build is a post.** The ship-first habit feeds the content engine: "I built this today" is the content.

---

[← Back to portfolio](../README.md)
