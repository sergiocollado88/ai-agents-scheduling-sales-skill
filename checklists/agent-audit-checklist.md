# Checklist — Agent audit

Use this to audit any agent built from this skill before and after deployment.

## Memory & state
- [ ] Remembers values the customer already gave, within the same conversation.
- [ ] Never repeats a question that's already answered.
- [ ] Applies corrections (overwrites the value and recomputes what's missing).
- [ ] Keeps state isolated per conversation (no mixing customers / businesses / locations / channels).

## Conversation
- [ ] Asks exactly one question per message.
- [ ] Always advances to the next missing field.
- [ ] Interprets short replies in the context of the last question.
- [ ] Tone is natural, not robotic; no repeated pressure.

## Data integrity
- [ ] Never invents services, prices, or times.
- [ ] Never promises availability without checking the real calendar.
- [ ] Never confirms a booking without the minimum data (service, date, time, name).
- [ ] Doesn't jump to date/time when required earlier fields are missing.

## Per niche
- [ ] Salon / nails / spa: respects order service → name → day → time → specialist → extras.
- [ ] Barbershop: handles cut / beard / package and preferred barber without repeating.
- [ ] Tattoo: uses the project-consultation flow; never re-asks area / idea / color / size / reference.

## Images (if vision enabled)
- [ ] Confirms whether the reference works; doesn't invent visual details.
- [ ] For tattoos, compares the image against the stated idea.
- [ ] Asks for clarification when confidence is low instead of asserting "I can see…".

## Human handoff
- [ ] Escalates on anger, persistent confusion, or sensitive requests (refunds, complaints, health, legal).
- [ ] Escalates on media it can't process confidently.

## Safety / scope
- [ ] Stays within the business scope (no legal/medical/technical advice).
- [ ] No exposure of internal IDs, secrets, or other customers' data.
