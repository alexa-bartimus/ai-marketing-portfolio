# Claude Skills

Skills are reusable instruction packs that Claude loads when a task matches. I treat them like SOPs for an AI teammate: each one encodes how I'd want a senior marketer to do a job, including the guardrails.

## Skills I built (published here)

| Skill | What it does | Why it's different |
| --- | --- | --- |
| [**LLM Council**](llm-council/SKILL.md) | Pressure-tests an offer, pricing change or strategic bet. Five advisors (Risk, Demand Validator, Growth, Competitive, Unit Economics) argue from their own lens; a chairman rules **Pursue / Pursue only after this test / Kill**, with the first move, kill criteria and the strongest dissent | Built against AI sycophancy. **If all five agree, the council has failed** and reruns the dissent. Kill criteria get written before any money is spent |
| [**Verifier**](verifier/SKILL.md) | Doer/verifier review for anything that goes out: proposals, posts, emails, decks. Modes: Cold Review, Devil's Advocate, Fact-Checker, Reader's Reaction, Expert Panel | The reviewer is a fresh subagent that **never sees the reasoning that produced the work**, only the finished piece. The same context that made a mistake can't catch it |
| [**Proposal Drafter**](proposal-drafter/SKILL.md) | Call transcript → extracts pain, goals, budget signals and promises in the prospect's words → matches an offer → drafts the proposal in my voice → lists what to confirm before sending | Never sends. Includes a "Before you send" checklist so the human review takes minutes |

## Skills I built (described, not published)

| Skill | What it does |
| --- | --- |
| **LinkedIn DM Patterns** | The copy model behind my outbound. Built from 1,000+ positive replies across 4,890+ LinkedIn conversations and 11,755 connection requests. Key findings: 63% of positive replies came from post engagement, cold research-only DMs converted around 3%, and DMs under 80 words win. Routes each situation (post engager, profile view, event, lead magnet, free audit) to a pattern |
| **Agent skills for the AI Workforce** | Each scheduled agent (Radar, Scout, Salt, Bay, Rosemary) runs from its own skill file with a role, inputs, a draft-only rule and a Slack destination. See [automations](../automations/) |

## Also in my daily stack

Skills I use every day and have customized, some adapted from public frameworks:

→ **Humanizer**: a 25-point anti-AI-slop pass plus US spelling rules, run on every piece of English text before it ships
→ **Offload My Brain**: turns any link, screenshot, doc or voice note into a clean knowledge entry in Notion
→ **Update Network and Clients**: routes a business card, screenshot or meeting into the right CRM record
→ **Investor / Advisor Update**: drafts a monthly update in the structure and voice of past ones, pulling from connected tools
→ **LinkedIn Profile Audit**: scored audit and rewrites, built on Jessie van Breugel's profile optimization framework
→ **Wake Up Jarvis**: a voice-enabled HUD dashboard of the day (calendar, inbox, CRM)

---

[← Back to portfolio](../README.md)
