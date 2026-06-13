# Example — WhatsApp booking flow (with state after each turn)

A full booking dialog for a beauty salon, showing how `conversation_state` evolves. The model
phrases each message; **code decides the next field**. Customer lines are kept realistic (some in
Spanish, as in the target market).

---

**State (start)**
```json
{ "current_step": "idle", "slots": {} }
```

**Customer:** Hola, quiero una manicure

**Agent:** ¡Hola! 💅 Claro que sí. ¿Para qué día te gustaría?

> Code captured `service = manicure` and advanced to the next missing field (`day`).
```json
{ "current_step": "ask_day", "slots": { "service": "manicure" } }
```

---

**Customer:** mañana

**Agent:** Perfecto, para mañana. ¿A qué hora te queda mejor?

> "mañana" interpreted as `day` because the last question was about the day.
```json
{ "current_step": "ask_time", "slots": { "service": "manicure", "day": "2026-06-14" } }
```

---

**Customer:** como a las 2

**Agent:** Tengo disponible mañana a las 2:00 o 2:30. ¿Cuál tomo?

> The agent offered **real** available slots — it did not promise a time blindly.
```json
{ "current_step": "confirm_time",
  "slots": { "service": "manicure", "day": "2026-06-14", "time_candidates": ["14:00","14:30"] } }
```

---

**Customer:** 2 está bien

**Agent:** Listo ✅. ¿A nombre de quién agendo la cita?

```json
{ "current_step": "ask_name",
  "slots": { "service": "manicure", "day": "2026-06-14", "time": "14:00" } }
```

---

**Customer:** Andrea

**Agent:** ¡Gracias, Andrea! Confirmo: **manicure** mañana **14 de junio a las 2:00 PM**. ¿Lo dejo agendado?

> Minimum data complete (service + day + time + name) → ready to confirm.
```json
{ "current_step": "confirm_booking",
  "slots": { "service": "manicure", "day": "2026-06-14", "time": "14:00", "name": "Andrea" } }
```

---

**Customer:** sí

**Agent:** ¡Tu cita quedó agendada! 💅 Te esperamos mañana a las 2:00 PM. Si necesitas cambiarla, escríbeme.

```json
{ "current_step": "booked",
  "slots": { "service": "manicure", "day": "2026-06-14", "time": "14:00", "name": "Andrea" } }
```

---

## Correction mid-flow (handled)

**Customer:** ay mejor que sea el viernes

**Agent:** Cambiado al **viernes** ✅. ¿Mantengo las 2:00 PM o prefieres otra hora?

> The agent overwrote `day` and recomputed what to confirm — it did **not** keep the old date.

---

## Key takeaways

- One question per message; never re-asked a captured value.
- Short replies interpreted in context of the last question.
- Real availability checked before proposing a time.
- Booking confirmed only after service + day + time + name.
- Correction applied immediately.
