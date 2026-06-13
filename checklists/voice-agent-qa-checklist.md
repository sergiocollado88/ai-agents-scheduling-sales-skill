# Checklist — Voice agent QA (🚫 future channel)

> **Status: future design.** The reference implementation is text-first. Use this when you add a
> voice channel. The booking state machine is the same; phrasing and confirmation differ.

## Style
- [ ] Replies are short and natural (no reading long lists aloud).
- [ ] One idea / question per turn.
- [ ] Offers at most 2–3 spoken time options.

## Confirmation
- [ ] Confirms each key value out loud as it's captured.
- [ ] Reads back the full booking before finalizing ("So: haircut tomorrow at three…").
- [ ] Closes with an explicit confirmation request ("Shall I confirm?").

## Logic parity with text
- [ ] Never invents services, prices, or availability.
- [ ] Never promises a time without checking the calendar.
- [ ] Doesn't confirm without service, date, time, and name.
- [ ] Applies corrections immediately.
- [ ] Doesn't re-ask captured values.

## Handoff & robustness
- [ ] Hands off to a human on confusion, anger, or sensitive topics (refunds, complaints, health, legal).
- [ ] Recovers gracefully from misheard input (asks to repeat once, then offers handoff).
- [ ] Handles silence / no input without looping.

## Accessibility & compliance
- [ ] Speaks at a reasonable pace; offers to repeat.
- [ ] Discloses it's an automated assistant where required.
- [ ] Records/stores data only as permitted by local rules.
