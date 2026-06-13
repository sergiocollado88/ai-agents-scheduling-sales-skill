# Example — Voice call flow (🚫 future / design)

> **Status: future design.** This skill's reference implementation is text-first. This example
> shows how the same booking logic should sound on a **voice** channel when you add one. The state
> machine is identical; only the phrasing gets shorter and confirmation more explicit.

Voice principles: short replies, natural tone, confirm each value, one idea per turn, repeat only
what's needed, close with explicit confirmation, hand off to a human on confusion/anger/sensitive
topics.

---

**Agent:** Hi, thanks for calling {{BUSINESS_NAME}}. How can I help?

**Caller:** I want a haircut.

**Agent:** Sure. What day are you thinking?

> Captured `service = haircut` → ask `day`. Short, one idea.
```json
{ "current_step": "ask_day", "slots": { "service": "haircut" } }
```

---

**Caller:** Tomorrow.

**Agent:** Got it, tomorrow. Morning or afternoon?

```json
{ "current_step": "ask_time", "slots": { "service": "haircut", "day": "tomorrow" } }
```

---

**Caller:** Afternoon, around three.

**Agent:** I have three or three-thirty. Which works?

> Offered real slots, spoken short. No blind promise.
```json
{ "current_step": "confirm_time",
  "slots": { "service": "haircut", "day": "tomorrow", "time_candidates": ["15:00","15:30"] } }
```

---

**Caller:** Three.

**Agent:** And your name?

```json
{ "current_step": "ask_name",
  "slots": { "service": "haircut", "day": "tomorrow", "time": "15:00" } }
```

---

**Caller:** Marco.

**Agent:** Thanks, Marco. So: haircut tomorrow at three. Shall I confirm?

> Explicit read-back + explicit confirmation request.
```json
{ "current_step": "confirm_booking",
  "slots": { "service": "haircut", "day": "tomorrow", "time": "15:00", "name": "Marco" } }
```

---

**Caller:** Yes.

**Agent:** Booked. See you tomorrow at three. Bye!

```json
{ "current_step": "booked",
  "slots": { "service": "haircut", "day": "tomorrow", "time": "15:00", "name": "Marco" } }
```

---

## Handoff example

**Caller:** *(frustrated)* This is the third time I'm calling about a refund!

**Agent:** I'm sorry about that. Let me get a team member to help you right away.

> Sensitive topic (refund) + frustration → immediate human handoff, no scripted loop.

---

## Text vs voice (same booking)

| Text | Voice |
|---|---|
| "Perfect 💇 What day would you like? We have openings this week." | "What day are you thinking?" |
| A list of 6 slots with emojis | "I have three or three-thirty — which works?" |
| Full confirmation message with all details | "So: haircut tomorrow at three. Shall I confirm?" |
