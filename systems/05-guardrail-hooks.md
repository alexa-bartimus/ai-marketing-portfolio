# Outbound Guardrail Hooks

**"I stopped trusting my AI team to follow the rules. So I made the rules unbreakable."**

`Claude Code hooks` `PreToolUse` `Python` `settings.json`

---

## The problem

Every agent in my workforce had the same rules in its instructions: draft only, never send; never use banned phrases; never contact anyone on the suppression list. Instructions work most of the time. "Most of the time" isn't good enough when the failure is emailing a current client's competitor or sending a message I never approved.

## What I built

Three `PreToolUse` hooks in Claude Code. A hook runs **before** any tool call and can block it. Because hooks live in settings, not in a prompt, they apply to every session and every subagent, and no agent can talk its way around them.

| Hook | Blocks | How |
| --- | --- | --- |
| **Draft-only** | Any tool call that sends, publishes, enrolls or books (email send, sequence start, post publish) | Matches tool names and actions against a deny list. Allows the draft version of the same action |
| **Voice bans** | Outgoing copy containing banned phrases, jargon nouns, em-dashes or AI tells | Scans the text arguments of draft-creating tools against my voice rules |
| **Suppression** | Any outreach to a person or domain on the permanent suppression list (current clients, open deals, recent touches) | Checks recipient emails and domains against the list before a draft is even created |

```mermaid
flowchart LR
    A["Agent decides to call a tool"] --> H{"PreToolUse hooks"}
    H -- "sends / publishes?" --> X1["⛔ blocked: draft-only"]
    H -- "banned voice?" --> X2["⛔ blocked: rewrite"]
    H -- "suppressed recipient?" --> X3["⛔ blocked: never contact"]
    H -- "clean" --> OK["Tool runs → draft lands in #approvals"]
```

## Why it matters for a marketing team

Most AI adoption stalls on trust: legal and brand teams won't let agents near customers because a prompt is only a suggestion. Guardrails in code change that conversation. The rule isn't "the AI is told not to." It's "the AI cannot."

Adapted from an open-source Claude revenue-engine pattern, and rebuilt around my own voice rules and suppression list.

---

[← Back to portfolio](../README.md)
