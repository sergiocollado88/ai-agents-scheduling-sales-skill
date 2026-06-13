# AI Agents for 24/7 Scheduling, Sales & Multichannel Support

A vendor-neutral, reusable **skill** (design guide) for building AI agents that book
appointments, sell, and handle conversations 24/7 across WhatsApp, web chat,
Instagram/Messenger, and voice (future) — for appointment-based local businesses.

It is **CRM-agnostic**: it describes a portable conversation contract (state machine + slots)
that you can implement on top of any backend. No proprietary platform is required.

> **License:** MIT. See [`LICENSE`](./LICENSE).
> **Status legend:** ✅ Ready · 🟡 Ready with config · 🔬 Partial · ⚠️ Sensitive · 🚫 Not implemented yet

---

## Contents

```txt
ai-agents-scheduling-sales/
  README.md                 ← you are here
  LICENSE                   ← MIT
  templates/                ← fill-in system-prompt + flow specs
    agent-scheduling-template.md
    agent-sales-template.md
    agent-hybrid-template.md
    tattoo-agent-template.md
    beauty-salon-agent-template.md
  examples/                 ← annotated conversation walkthroughs
    whatsapp-flow-example.md
    tattoo-flow-example.md
    voice-call-flow-example.md
    bad-vs-good-responses.md
  checklists/               ← audit & QA lists
    agent-audit-checklist.md
    whatsapp-qa-checklist.md
    voice-agent-qa-checklist.md
```

---

## 1. What this skill is

A practical playbook for designing, configuring, testing, and auditing **conversational AI
agents** for businesses that work by appointment. It encodes the rules that separate a useful
agent from a frustrating one: it **remembers**, **doesn't repeat questions**, **asks one thing
at a time**, **never invents availability**, and **hands off to a human** when needed.

The core idea: **the model writes, but code decides the next field.** The AI interprets what
the customer said; a deterministic state machine decides what is still missing and what to ask
next. This keeps conversations on-rails and prevents hallucinated bookings.

## 2. Who it's for

- Builders integrating an AI booking/sales agent into **any** CRM, scheduler, or messaging stack.
- Agencies and freelancers configuring agents for beauty/local-service clients.
- Product teams that want a shared, auditable standard for agent behavior.

You do **not** need a specific platform. If your system can store a small JSON blob per
conversation and call an LLM, you can implement this skill.

## 3. Agent types

| Type | Goal | What it does |
|---|---|---|
| **Scheduling (24/7)** | "hi" → confirmed appointment | Understands the service, asks only for missing data, checks real availability, books, confirms, handles changes/cancellations/reminders. |
| **Sales** | Interest → intent | Answers questions, qualifies, recommends services, handles objections, guides to booking/consult/deposit — without robotic pressure. |
| **Hybrid** (recommended default) | All of the above | Attends + sells + books + follows up + recovers customers + requests reviews + answers FAQs. |

See [`templates/`](./templates) for a starting prompt per type.

## 4. Supported niches

- Beauty salons
- Nail salons
- Barbershops
- Hair salons
- Spas
- Esthetics / skincare
- Lashes & brows
- Tattoo studios
- Any appointment-based local business

The **business type** changes the greeting, copy, and — most importantly — the **flow**.
Appointment niches share a booking flow; **tattoo studios use a project-consultation flow**
(understand the project first, schedule later).

## 5. Conversational principles (non-negotiable)

1. **Per-conversation memory** — keep state per conversation; never mix customers, businesses,
   locations, or channels.
2. **No repeated questions** — never ask for a value already captured.
3. **One question per message.**
4. **Always advance** to the next missing field.
5. **Interpret short replies** in the context of the last question asked
   (after "what day?", "tomorrow" = date; after "what time?", "2" = 2:00).
6. **Never invent** services, prices, or availability.
7. **Never promise availability** without checking the real calendar.
8. **Never confirm** a booking without the minimum data (service, date, time, name).
9. **Apply corrections** — if the customer changes a value, update it and recompute what's missing.
10. **Human handoff** — escalate on anger, persistent confusion, or sensitive requests
    (refunds, complaints, health, legal).

## 6. Image rules (vision-enabled channels)

Apply only when image analysis is enabled. When it is:

- Analyze the image and **confirm whether it works as a reference**.
- For tattoos, **compare the image with the customer's stated idea**.
- If unsure, **ask for clarification** — do not guess.
- **Never invent** visual details. Don't say "I can see…" without confidence.
- If the image doesn't match what the customer said, **ask carefully**.

When vision is **off**, the agent must not claim to "see" anything — it asks the customer to
describe, or hands off. See [`examples/tattoo-flow-example.md`](./examples/tattoo-flow-example.md).

## 7. Call / voice rules (🚫 future design)

Voice is described as a **future channel**. When you add it, a voice agent should:

- Give **shorter** replies than in text; natural tone.
- Confirm each key value out loud; **one idea per turn**.
- Repeat only what's needed; **close with an explicit confirmation**.
- **Hand off to a human** on confusion, anger, or sensitive topics.

See [`examples/voice-call-flow-example.md`](./examples/voice-call-flow-example.md) and
[`checklists/voice-agent-qa-checklist.md`](./checklists/voice-agent-qa-checklist.md).

## 8. Per-business flows

**Salon / nails / hair / spa / esthetics / lashes / brows**
```txt
service → name → day → time → specialist (if any) → extras (design/removal/maintenance)
```

**Barbershop**
```txt
cut / beard / package → preferred barber → date → time
```

**Tattoo studio (project consultation)**
```txt
body area → idea/design → visual reference → black & grey or color →
approximate size → style → new/rework/cover-up → name → consult or booking
```
Never re-ask area, design, color, size, or reference once answered.

## 9. Adapting the skill to any CRM

The skill depends only on a **portable conversation contract**, not on any vendor:

- **`conversation_state`** — a per-conversation record with a `current_step` (flow position) and
  the captured fields.
- **`slots`** — the typed fields you collect (service, name, date, time, location, specialist,
  plus tattoo-specific ones). See the slot tables in the templates.
- **`metadata`** — a JSON bag for intermediate context (selected IDs, confirmation flags,
  pending date/time mentioned before a service was chosen, etc.).
- **state machine** — code reads `current_step`, the LLM interprets the reply, code updates the
  slots and computes the next missing field, then the LLM phrases the single next question.

Per-turn loop:
```txt
1. read state            (current_step + captured slots)
2. detect last field asked
3. interpret reply (LLM)  ← interpretation only, no decisions
4. update state           (save/overwrite; apply corrections)
5. compute next missing field (CODE, not the LLM)
6. reply with ONLY that next field (one question per message)
```

To port to your stack: map `conversation_state` to a row/document keyed by conversation,
implement availability/booking against your scheduler, and wire **vision-enabled image
analysis** and **human handoff** to your channels. Nothing here assumes a specific database,
queue, or model provider.

## 10. Testing an agent before production

1. Pick the niche and agent type; start from the matching [`template`](./templates).
2. Load the **real** catalog (services, prices, locations, specialists). The agent must only use
   what exists.
3. Run the [`whatsapp-qa-checklist`](./checklists/whatsapp-qa-checklist.md) end-to-end.
4. Verify the state machine: code decides the next field; the LLM only interprets.
5. Audit with the [`agent-audit-checklist`](./checklists/agent-audit-checklist.md).
6. For voice, also run the [`voice-agent-qa-checklist`](./checklists/voice-agent-qa-checklist.md).
7. Iterate via **configuration and prompt** only — keep booking/availability/payment logic behind
   your reviewed backend.

> A good agent isn't the one that talks pretty — it's the one that **remembers, doesn't repeat,
> advances, doesn't invent, and confirms with real data.**

---

## Contributing

Issues and PRs welcome. Keep everything **vendor-neutral**: no proprietary names, secrets,
internal IDs, or private endpoints. Use the generic concepts above (`conversation_state`,
`metadata`, `slots`, state machine, booking flow, vision-enabled image analysis, human handoff).
