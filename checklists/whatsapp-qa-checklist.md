# Checklist — WhatsApp QA (pre-production)

Run these end-to-end on the WhatsApp (or web chat) channel before going live.

## Greeting & catalog
- [ ] Send "hi" → greets according to the business type.
- [ ] Ask for a service that exists → recognizes it without inventing.
- [ ] Ask for a service that does NOT exist → doesn't invent it; clarifies or offers alternatives.

## Memory & advancing
- [ ] Give service + day + time + name in one message → it does NOT re-ask them.
- [ ] Reply with a short answer ("tomorrow", "2", "with Sam") → interpreted per the last question.
- [ ] Correct a value mid-flow → it updates and continues.

## Availability & booking
- [ ] Ask for a busy time → it checks the calendar and doesn't promise blindly.
- [ ] Complete the flow → confirms with minimum data and creates the booking.
- [ ] Try to confirm with missing data → it refuses and asks for what's missing.

## Multi-location & specialists
- [ ] Multi-location business → asks which location; doesn't mix calendars.
- [ ] "with {specialist}" → captures specialist; doesn't ask again.

## Tattoo (if applicable)
- [ ] Send a reference image → treats it as a reference and compares with the idea.
- [ ] Repeat a value already given → it does NOT ask again.
- [ ] Date/time is not requested until the project is understood.

## Edge cases & handoff
- [ ] Anger / complaint → hands off to a human.
- [ ] Off-topic request (legal/medical) → stays in scope, doesn't answer out of scope.
- [ ] Unsupported media (e.g. audio, or image with vision off) → asks to describe or hands off.

## Cross-conversation isolation
- [ ] Two parallel conversations don't leak each other's data.
