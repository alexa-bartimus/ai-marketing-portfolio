# Signal → Outbound Engine

**Outbound that starts from a reason to reach out. Agents hunt buying signals, score them through a hard-gated routing tree, and draft the first touch. I hit send.**

`Claude Code` `Apollo` `Attio` `HeyReach` `Smartlead` `Superhuman` `Oxygen` `Sales Navigator` `Slack`

---

## The problem

Most cold outbound is a list plus a template. It burns domains and gets ignored. For a narrow ICP (seed to Series C healthcare and healthtech companies with a marketing leadership gap), the right moment matters more than volume: a fresh raise, an FDA clearance, a new hire, someone posting a "first marketer" role.

## The routing tree

```mermaid
flowchart TD
    T["⟳ Weekdays 6:05 AM<br/>Saffron hunts signals"] --> C["Capture account + signal + date in CRM"]
    C --> SUP{"Suppress check<br/>client? open opp? touched &lt;45 days?"}
    SUP -- yes --> STOP1["⛔ Hard stop<br/>surface to Alexa, never re-route"]
    SUP -- no --> ICP{"ICP gate<br/>seed to Series C healthcare,<br/>shipping, marketing gap?"}
    ICP -- fails --> STOP2["⛔ Skip permanently"]
    ICP -- passes --> EN["Enrich: funding, headcount,<br/>marketing leader?, regulated surface"]
    EN --> SC["Score + tier<br/>4·gate + 3·S1 + 3·S3 + 3·S2 + 2·S4 + 1·S5 + 1·S6 − penalties"]
    SC --> HOT["HOT 12–17<br/>my own 1:1 video + Pepper"]
    SC --> WARM["WARM 7–11<br/>Pepper sequence"]
    SC --> COLD["COLD 4–6<br/>watch list"]
    HOT --> P["Pepper researches + drafts<br/>10-beat email + LinkedIn DM"]
    WARM --> P
    P --> AUD{"Self-audit<br/>first line unfakeably specific?<br/>no banned tropes?"}
    AUD -- no --> ESC["⛔ Escalate"]
    AUD -- yes --> APP["✋ #approvals<br/>one item, one decision"]
    APP --> SEND["Next run: send"]
```

**Signals watched:** health-AI funding rounds, FDA clearances, intent data, LinkedIn leadership moves, and "founding / first marketer" job posts.

**ACT-THIS-WEEK rule:** a raise in the last 60 days **and** a verified leadership gap.

## The rails it feeds

| Rail | Stack | Purpose |
| --- | --- | --- |
| The Brain | Claude Code → Apollo → LinkedIn automation (25/day) → CRM | Fractional retainer, healthcare ICP |
| Orchestrated GTM | Claude Code → Sales Nav → Oxygen → HeyReach LinkedIn + Smartlead email → CRM | Broader founder and marketing-leader ICP |
| Signal Leads | "First marketer" hiring signal → sheet → Superhuman (~25/day) → CRM dedup | Companies hiring their first marketer |
| Healthcare Leads | Healthcare ICP list → Superhuman (5/day) | Niche, high-touch |
| Content → Pipeline | Post engagers + profile viewers → unified signal table → AI tier score → **drafts** DMs (never auto-sends) | Warm inbound from my own audience |

## Scout 🥷: the morning DM drafter

Every morning at 7:31 a sidekick reads the Sales Navigator list I drop in Slack, buckets each person by ICP (founders and CEOs vs. marketing leaders on lean teams), and writes a voice-matched first-touch DM for each. Founders get a direct, problem-first note. Marketing leaders get a note that leans into the craft and offers a small first step. Everything lands in #outbound-drafts. I send every message myself.

## The DM model behind it

The copy rules come from my **LinkedIn DM Patterns** skill, built from 1,000+ positive replies (Interested, Info Request, Meeting Request) across 4,890+ outbound conversations and 11,755 connection requests. It covers post-engagement openers, research-based cold DMs, lead magnet delivery, profile-view triggers, event follow-up and free-audit offers. See [skills](../skills/).

## What I learned

→ **Suppression first, scoring second.** The most expensive outbound mistake is emailing a current client's peer or an open deal. The suppress check runs before anything else and can't be overridden by the agents.
→ **Keep the ICP narrow in code, not in a prompt.** Broader experiments get their own walled-off lane so they never leak into the core healthcare motion.
→ **One item, one decision.** Approval posts carry exactly one ask and a file link. That's what keeps a daily review under five minutes.

---

[← Back to portfolio](../README.md)
