# Presentation Quality Auditor

**v0.1.0 prerelease · experimental · instructions-only Manus Skill**

A read-only audit method for an existing, finished PPTX or PDF before it is sent or presented. It specifies prioritized corrections without modifying the original. Runtime instructions are in **Spanish**; public documentation is in **English**.

## Scope and output

The method covers narrative and clarity, visual composition and readability, brand compliance against supplied authorized guidelines (or internal consistency without them), figures and charts against supplied data and internal coherence, and technical issues observable with the available tools. It does not perform exhaustive external fact-checking.

The intended default output is one `presentation-quality-audit.md`: a contextual verdict, localized findings with evidence and severity, proposed corrections, explicit slide/layer coverage, useful strengths and pending checks. Severity, evidence and coverage remain separate; there is no arbitrary quality score.

The Skill does **not** create or edit decks, reconstruct brand guidelines, execute embedded content or authorize uploads or publication. It does not certify accessibility, compatibility, editability or PowerPoint rendering. Missing representations require qualified or partial conclusions.

## Use and installation

Runtime: [`skills/presentation-quality-auditor/SKILL.md`](skills/presentation-quality-auditor/SKILL.md), with four references. See [usage examples](examples/usage.md).

Supply the presentation and identify its version, audience, purpose and intended use when relevant. Provide authorized brand guidelines or supporting data explicitly. Audit permission is separate from permission to edit, access external sources or transfer private files.

Download the native [v0.1.0 `.skill` package](dist/presentation-quality-auditor-v0.1.0.skill) and use the Skill import/add flow supported by your Manus interface, if available. Interface-specific installation and automatic activation have **not** been tested. Downloading or packaging does not establish account installation.

## Validation and resources

The official structural validator and packager completed successfully on 27 November 2026. The five method files match the shared design candidate; only a license notice was added to the distribution copy. **No PPTX/PDF behavioral test, account installation, automatic activation, editability check or PowerPoint opening/rendering test has been performed.** All seven behavioral cases remain planned, with no fixtures or test reports. See [VALIDATION.md](VALIDATION.md) and the [original Spanish test plan](tests/TEST-PLAN.es.md).

Available read-only file inspection capabilities are required; PowerPoint and paid APIs are not universally required. OCR, rendering, Slides inspection and requested external research are conditional. Manus may consume its usual credits; extensive or parallel work and optional billable services may increase costs. Additional paid services require disclosure and authorization. There are no savings or production-readiness claims.

## License

[MIT](LICENSE), copyright 2026 Samuel Martínez Ballesteros. Provided as is, without warranty. No third-party brand assets or client presentations are included.

See [CHANGELOG.md](CHANGELOG.md).
