# Example — Tattoo project-consultation flow (with vision)

Shows the project-discovery flow, vision-enabled reference handling, and the reference-mismatch
case. The agent understands the project first, then coordinates a valuation.

---

**State (start)**
```json
{ "current_step": "project_discovery", "slots": {} }
```

**Customer:** Hola, quiero tatuarme

**Agent:** ¡Hola! Con gusto te ayudo a coordinar tu proyecto 🎨. ¿En qué parte del cuerpo lo quieres?

```json
{ "current_step": "ask_body_area", "slots": {} }
```

---

**Customer:** en el antebrazo

**Agent:** Perfecto, antebrazo. ¿Qué idea o diseño tienes en mente?

```json
{ "current_step": "ask_idea", "slots": { "body_area": "antebrazo" } }
```

---

**Customer:** una cabra

**Agent:** ¡Genial! ¿Tienes alguna referencia visual que puedas enviarme?

```json
{ "current_step": "ask_reference", "slots": { "body_area": "antebrazo", "idea": "cabra" } }
```

---

**Customer:** *(sends an image)*

> Vision is enabled. The reference subject is detected with low confidence, and it doesn't match
> the stated idea ("cabra"). The agent asks carefully instead of asserting.

**Agent:** Recibí la referencia ✅, pero no me coincide claramente con "una cabra". ¿Quieres que el diseño sea una cabra, o usamos esta imagen como inspiración?

```json
{ "current_step": "ask_reference",
  "slots": { "body_area": "antebrazo", "idea": "cabra",
             "reference": { "received": true, "matches_idea": false, "confidence": "low" } } }
```

---

**Customer:** sí que sea una cabra, esa imagen es solo inspiración

**Agent:** Entendido 🐐. ¿La quieres en negro y gris o a color?

```json
{ "current_step": "ask_color",
  "slots": { "body_area": "antebrazo", "idea": "cabra",
             "reference": { "received": true, "use_as": "inspiration" } } }
```

---

**Customer:** negro y gris

**Agent:** ¿Qué tamaño aproximado tienes en mente? (por ejemplo en cm)

```json
{ "current_step": "ask_size",
  "slots": { "body_area": "antebrazo", "idea": "cabra", "color": "black_and_grey" } }
```

---

**Customer:** como 15 cm

**Agent:** Perfecto. ¿Es un tatuaje nuevo, un retoque o un tapado (cover-up)?

> Note: the agent never re-asked body area, idea, or color — they're already captured.
```json
{ "current_step": "ask_work_type",
  "slots": { "body_area": "antebrazo", "idea": "cabra", "color": "black_and_grey", "size": "15cm" } }
```

---

**Customer:** nuevo

**Agent:** Genial. ¿A nombre de quién agendo la valoración?

```json
{ "current_step": "ask_name",
  "slots": { "body_area": "antebrazo", "idea": "cabra", "color": "black_and_grey",
             "size": "15cm", "work_type": "new" } }
```

---

**Customer:** Luis

**Agent:** Gracias, Luis. Con esto coordino tu **valoración** para una cabra en negro y gris, ~15 cm, en el antebrazo. ¿Te propongo opciones de día para la valoración?

```json
{ "current_step": "outcome_valuation",
  "slots": { "body_area": "antebrazo", "idea": "cabra", "color": "black_and_grey",
             "size": "15cm", "work_type": "new", "name": "Luis" } }
```

---

## Key takeaways

- Project understood **before** any date/time.
- Vision used carefully: low confidence + mismatch → asked, did not assert "I can see…".
- No captured field (area, idea, color, size) was ever re-asked.
- Closed toward a **valuation**, not an improvised time.
