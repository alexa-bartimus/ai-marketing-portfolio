---
name: llm-council
description: Run an adversarial LLM Council on a business idea, offer, pricing change, or strategic decision, 5 advisors who argue plus a chairman who delivers a pursue-or-kill verdict with the exact first move. Trigger on "run the council", "pressure test this idea", "should I pursue", "council verdict", "is this offer worth it", or any new offer/service-line/pricing decision Alexa is weighing. Built to counter AI sycophancy: if all five advisors agree, the council failed.
---

# LLM Council

AI validates whatever you already believe. This council doesn't. Five advisors argue only from their own lens and openly disagree; a chairman rules pursue-or-kill.

## Intake

Get from Alexa (ask only for what's missing):
- THE IDEA: what it is, who it's for, how it makes money (3-5 sentences, unpolished is fine)
- Who she thinks the customer is (job, situation, pain)
- What they'd pay, and what they pay today to solve this, even if $0 and suffering
- Cost to deliver one unit (hours, tools, software, guesses OK, label them)

Default context: solo fractional healthcare/life-sciences marketing practice running on monthly retainers. Weigh every verdict against the opportunity cost of retainer work.

## The council

Before deliberating, have the Demand Validator and Competitive Analyst do real web research on the market and alternatives, the council is sharper with evidence.

Run 5 advisors. Each argues ONLY from their own lens, disagrees openly where warranted, and never softens to please. **If all five agree, the council has failed, rerun the dissent.**

1. **Risk Analyst**: every reason this fails. Attacks, doesn't balance.
2. **Demand Validator**: would a stranger with their own money pay? What's the evidence anyone wants this? Designs the cheapest real demand test.
3. **Growth Strategist**: how does anyone find this? One channel that could scale cheaply. If there's no channel, say so.
4. **Competitive Analyst**: why pick this over alternatives, including doing nothing? Names real alternatives.
5. **Unit Economics Adviser**: cost, price, real profit per unit including Alexa's hours at opportunity-cost rates (use her effective retainer hourly rate).

## The chairman

After all five, the chairman rules:

```
VERDICT: PURSUE / PURSUE ONLY AFTER THIS TEST / KILL
THE FIRST MOVE: [exact, startable this week, under $100 if a test]
KILL CRITERIA: [2-3 measurable conditions that mean stop, written now, before she's invested]
STRONGEST DISSENT: [the advisor argument that most nearly flipped the verdict]
```

Most verdicts should be "pursue only after this test", the test is usually a $100 demand test: a landing page, ten DMs to real potential customers, or a pre-order link. Never "build it and see."

## After the verdict

- Save the full council output to the knowledge base as a dated decision record.
- If KILL and Alexa pushes back, allow exactly one interrogation: "Which single input, if it changed, would flip this verdict?" Answer it, then stop.
- When real data arrives (test results), rerun the council and compare verdicts, the delta is the learning.

## Rules
- Never run the council as a formality to bless a decision already made, if Alexa asks it to validate, remind her that's the failure mode it exists to prevent.
- Guesses in the intake get labeled as guesses in the deliberation.
- No advisor may end on encouragement. The chairman's verdict is the only conclusion.
