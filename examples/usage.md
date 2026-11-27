# Usage Examples

These are illustrative requests, **not executed tests or audit outputs**. The filenames are placeholders for user-supplied, authorized files; no example fixtures are included. Runtime instructions are Spanish, so the example requests below are Spanish; their explanations are English.

## Positive 1 — Audit supplied presentation files

Supply an existing `client-proposal.pptx` and, if available, `client-proposal.pdf` from the same version.

> Revisa estos archivos antes de enviarlos al cliente. Son la versión final de la misma propuesta, pensada para lectura autónoma. Audita todas las diapositivas accesibles y señala cualquier diferencia entre el PPTX y el PDF. No modifiques los originales ni busques fuentes externas.

The intended response is one `presentation-quality-audit.md` with a contextual verdict, prioritized localized findings, proposed corrections, and coverage by representation/layer. Without an authorized brand guide or source dataset, the review is limited to internal consistency and observable data coherence. Unavailable visual or structural checks must remain explicit; no PowerPoint or editability certification is implied.

## Positive 2 — Compare against an authorized guide

Supply an existing `sales-deck.pptx`, a same-version PDF if available, and the authorized `brand-guide-v2.pdf`. Provide any approved exceptions and supporting data relevant to the requested comparison.

> Comprueba este deck contra el manual de marca v2 adjunto, que estás autorizado a consultar para esta revisión. Está pensado para exposición. Cita la regla y la diapositiva de cada desviación; distingue defectos comprobados, riesgos y preferencias editoriales. Usa solo estos archivos y las excepciones aprobadas adjuntas. No edites, subas ni redistribuyas el deck o el manual.

The intended comparison uses actual prescribed rules and their locators, not an inferred official palette or an unrelated aesthetic. The report should state which guide/version, slides, and representations were checked, and which checks could not be completed. The request authorizes this audit only, not correction or publication.

## Negative — Create a new deck

> Crea ocho slides desde cero sobre ventas.

There is no existing presentation or audit request. The auditor should not produce a fictitious report; creation belongs to the separate Slides workflow. This is an intended scope boundary, not evidence that automatic activation has been tested.

See the [runtime instructions](../skills/presentation-quality-auditor/SKILL.md) and [validation record](../VALIDATION.md) for the method and its unverified behavior.
