# The AI Workforce

**A 26-agent marketing org that runs two businesses. I set the outcomes. The agents do the drafting. Nothing goes out without my yes.**

`Claude Code` `Claude subagents` `Opus / Sonnet / Haiku` `Slack` `Asana` `Notion` `Scheduled tasks` `Cloud routines`

---

## The problem

A fractional marketing leader is one person doing the job of a team: content, outbound, signal research, client delivery, inbox, calendar and the books. Hiring that team costs more than a seed-stage client pays. Doing it alone means the pipeline dies every time delivery gets busy.

## What I built

A hub-and-spoke org of AI agents with real job descriptions, lanes, models matched to the work, and hard rules about what each one may and may not do.

```mermaid
flowchart TD
    A["Alexa (Fractional Marketing Leader)<br/>sets outcomes, approves anything external"] --> B["Bay 🍃 Chief of Staff<br/>Opus · routes work to a lane"]
    B --> S["Salt 🧂 Memory-keeper<br/>Sonnet · standup, decisions log, fixes"]
    B --> D1["Sage 🌿 Content"]
    B --> D2["Pepper 🌶️ Outbound"]
    B --> D3["Saffron 🌅 Signals"]
    B --> D4["Basil 🌿 Operations"]
    B --> D5["Rosemary 🌿 Clients"]
    B --> D6["Ginger 🫚 Education"]
    B --> D7["Dill 🌱 Research"]
    D1 --> K1["content-scheduler · carousel-renderer"]
    D2 --> K2["prospect-researcher · sequence-drafter · Scout 🥷"]
    D3 --> K3["funding-scanner · fda-scanner"]
    D4 --> K4["email-manager · calendar-scheduler · sop-writer · bookkeeper"]
    D5 --> K5["transcript-summarizer · followup-writer"]
    D7 --> K7["trend-scanner · quote-sourcer · Radar 📡"]
```

| Tier | Role | Model | Can spawn | Job |
| --- | --- | --- | --- | --- |
| 0 | Me (fractional marketing leader) | human | n/a | Set outcomes, approve every external action |
| 1 | Chief of Staff (Bay) | Opus | rarely | Default interface. Routes an outcome to the right lane |
| 1.5 | Memory-keeper (Salt) | Sonnet | civilians | Institutional memory, governance, daily standup, proposes fixes and promotions |
| 2 | 7 Directors | Opus / Sonnet | sidekicks + civilians | Own a lane, produce the deliverable |
| 3 | 17 Sidekicks | Haiku | no | One narrow job each |
| 4 | Civilians | Haiku | no | Ephemeral parallel fan-out, no file |

## How a request flows

1. I state an **outcome**, not a task list.
2. Bay picks the lane and hands one outcome plus context to a Director.
3. The Director builds the deliverable, spawning sidekicks as needed, and stops at every external gate.
4. Salt logs what happened for the standup.
5. Bay returns the deliverable to me.
6. ✋ **I approve the one external action** (publish, send, enroll, book).
7. On the next run, the Director executes it.

## The guardrails (the part most AI builds skip)

Every agent, no exceptions:

→ Never publish, send, enroll, post or message a live external surface without my approval
→ Never move money
→ Never edit the hand-curated voice, brand and context files
→ Never broaden the outbound ICP
→ Banned phrases, jargon nouns and em-dashes never ship
→ Suppression lists are permanent

The guardrails started as instructions. They now live in code: three `PreToolUse` hooks enforce draft-only, voice bans and the suppression list across every session and subagent. See [Outbound guardrail hooks](05-guardrail-hooks.md).

## The Slack operating map

Every lane reports to its own channel on a schedule, and one roll-up lands each weekday morning.

| Channel | Lane | When |
| --- | --- | --- |
| #signals | Saffron: health-tech raises, FDA clearances, leadership hires | Weekdays 6:45 AM |
| #outbound-drafts | Scout: first-touch LinkedIn DMs, bucketed by ICP | Daily 7:31 AM |
| #content | Radar Reddit pulse, Sage reach scoreboard + proof post | Daily 7:00 / 7:45 AM |
| #ops | Basil morning check-in | Weekdays 7:30 AM |
| #outbound | Pepper follow-ups, retainer scoreboard, pace warning | Weekdays 8:30 AM |
| #daily roll-up | Goal scoreboard, yesterday's top 3, today's top 3, overdue asks | Weekdays 9:15 AM |
| #clients | Rosemary: meetings into next steps + follow-up drafts | Weekdays 6:30 PM |
| #approvals | The one yes/no queue | Weekdays 4:30 PM |
| #system-health | Salt checks every scheduled task, flags failures | Weekdays 4:15 / 4:30 PM |

## The daily loop with a human teammate

A human ops lead runs the day alongside the agents:

Lanes post 6:40 to 8:30 AM → the 9:15 roll-up gives a scoreboard and a numbered top 3 → she replies in thread (`1 done · 2 blocked · 3 tomorrow`) → at 4:30 Salt nudges if there's no reply and copies blocked items into #approvals → tomorrow's roll-up opens with yesterday's results. Asks waiting 3+ working days are listed first. Fridays end with a loop score.

The roll-up and Salt run as cloud routines, so the loop keeps going when my laptop is closed.

## What I learned

→ **Name the roles, not "agents."** A CoS, a memory-keeper, directors and sidekicks made it obvious who owns what, and made the system easy to explain to a human hire.
→ **Match the model to the job.** Opus for judgment, Sonnet for operations, Haiku for narrow repeatable work. It keeps cost down without lowering quality where it matters.
→ **Approval is the product.** The system is only trustworthy because the external action is always one ✅ away and never automatic.
→ **Systems break quietly.** A reinstall wiped the Slack-posting tasks once. Salt's daily health check exists because of that week.

---

[← Back to portfolio](../README.md)
