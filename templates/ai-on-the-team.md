# Template: AI Enablement Campaign Playbook ("AI on the Team")

The full go-to-market playbook I built to launch an AI enablement offer for marketing teams. It covers the path from a stranger's feed to a signed kickoff, the ICP and signals, the channel plan, a launch calendar, the funnel math, every message ready to load, the call script and the decisions only the owner can make.

**Live landing page from this campaign:** [alexabartimus-ai.netlify.app](https://alexabartimus-ai.netlify.app)

---

## 1. The path: eight stages, one ask

```mermaid
flowchart LR
    F["01 Find<br/>ICP + signals"] --> R["02 Reach<br/>posts, DMs, email"] --> L["03 Land<br/>page + scorecard"] --> B["04 Book<br/>20-min AI fit call"] --> C["05 Confirm<br/>instant email + prep"] --> CA["06 Call<br/>fit + recommend"] --> D["07 Decide<br/>recap + pay link"] --> K["08 Kickoff<br/>intake + start date"]
    R -. no reply .-> N["Newsletter list"]
    L -. no booking .-> S["Scorecard DM"]
    CA -. no-show .-> RS["Reschedule email"]
    D -. not yet .-> CI["Day-4 check-in → monthly nurture"]
    N -. re-enters .-> L
```

Nobody falls out of the path. Every touch points to the same 20-minute call, and a 2-minute self-assessment scorecard catches people who aren't ready to book.

## 2. Who we're reaching

**The fit:** B2B, 20 to 500 employees, US. A marketing team of 3 to 15. Already pays for ChatGPT Team/Enterprise, Copilot, Claude or Gemini. Titles: VP/Head/Director of Marketing, Marketing Ops lead, founder at companies under 50. Healthcare and health tech first, then B2B SaaS.

**Signals that move someone up the list:**
1. A marketing job post that asks for "AI tools" or "AI workflows"
2. A company AI rollout or enterprise AI deal announced
3. The marketing leader posted or commented about AI, AI content or team workload
4. A new marketing leader, under 6 months in seat
5. They engaged with one of my AI posts (beats every other signal)

**Route elsewhere:** teams of one or two go to a smaller solo offer. Skip companies whose legal team bans gen AI, agencies looking to resell, and enterprises with a central AI team.

## 3. Channels: content first, outbound follows the engagement

In the DM reply data behind my outreach, **63% of positive replies came from people who had engaged with a post.** So posts go out first and outreach starts with whoever responds.

| Channel | What runs | Volume |
| --- | --- | --- |
| LinkedIn posts | A "chat window vs. teammate" series. One real workflow on screen a week, one "comment TEAMMATE for the scorecard" post a week | 3 posts/week |
| Engager DMs | Anyone in the ICP who engages gets a connection note, then one question | All ICP engagers |
| Scorecard delivery | Link by DM, one follow-up | Everyone who asks |
| Cold LinkedIn | Signal-based DMs, two messages max, then email | ~100 requests/week |
| Cold email | 4-step sequence from secondary domains, never the main domain | Up to 50/day once warm |
| Newsletter | One issue on the idea + scorecard; outbound non-repliers land here | 1 issue, then monthly |
| Live workshop | "Build your first AI teammate in 45 minutes." Recording becomes the follow-up asset | One session |

**Three angles to test, one per person:** the chat window ("licenses, no shared way to use them"), brand ("everything AI writes sounds like nobody"), and the plate ("your team is learning AI on top of a full job"). After two weeks, cut the weakest.

## 4. Calendar: warm up in December, go loud in January

New sending domains need 2 to 3 weeks of warmup, and cold outreach in late December gets ignored. So December builds the audience and the plumbing; outbound opens the first full week of January, with a workshop three weeks later and a review that cuts the weakest angle.

## 5. The math

An interactive funnel calculator: people reached → positive reply rate → booked → showed → closed → average first purchase, solving for **how many people you need to reach a month to land one client a week**. Starting values are labeled as planning assumptions and replaced with real numbers after two weeks. Benchmarks from vendor reports are cited next to the inputs.

## 6. Outbound copy (sample)

**Track A: they engaged with my post**

> Thanks for connecting, {{first_name}}.
>
> Curious what made that post land for you.
>
> Is your team building with AI yet, or is it still mostly one-off chats?

**Track C: cold, with a signal**

> {{first_name}}, saw {{company}} is hiring a {{role}} and the post asks for AI experience.
>
> Usually that means AI is on the roadmap but nobody owns it yet.
>
> I train marketing teams to build AI into their workflows, with the brand built in, so it works like a teammate.
>
> Is that on your list for 2027?

The full playbook has four tracks (engagers, scorecard requests, cold with signal, cold email) and six post-booking emails: instant confirmation, 24-hour prep, no-show, same-day recap with a recommendation and pay link, day-4 check-in, and welcome + intake.

## 7. The call: twenty minutes, one recommendation

| Minutes | What happens |
| --- | --- |
| 0–3 | Start from their booking-form answers and scorecard result |
| 3–10 | How AI is used today: who, for what, who checks the output, what off-brand would cost |
| 10–15 | Show, don't tell: one workflow from my own system, start to finish, under 3 minutes |
| 15–20 | One recommendation: the option, the price, the start date |

A decision table maps what they say (and their scorecard tier) to one of three offers: a 5-day workflow review, a 4-week champion sprint, or a 6-week team install.

## 8. Decisions only the owner can make

Pricing, a separate booking link so automations can tell call types apart, whether booking receipts may send automatically (an exception to "nothing sends on its own"), who owns cold email, secondary domains, a CAN-SPAM mailing address, the landing page subdomain, and the workshop date.

---

[← Back to templates](README.md)
