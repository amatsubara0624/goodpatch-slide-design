---
name: goodpatch-slide-design
description: Create or redesign business presentations, executive reports, proposal decks, and explanatory diagrams as editable PPTX deliverables with supporting PNG/SVG figures. Use when the user asks for Goodpatch-like visual quality, restrained color, clear information hierarchy, polished diagrams, or a coherent slide narrative. Apply the workflow across Codex and Claude Code when the same project skill is shared.
---

# Goodpatch Slide Design

Use this skill to turn rough notes, analysis, requirements, or source material into a clear business narrative, an editable 16:9 PPTX, and—when useful—standalone PNG/SVG diagrams and slide previews. Treat “Goodpatch-like” as a design direction, not as a request to copy Goodpatch’s proprietary assets, wording, or exact brand identity.

## Communication job

Before drawing or writing slides, define one sentence:

> By the end, **[audience]** should **[outcome]** because **[central takeaway]**.

Identify the audience, purpose (educate, persuade, sell, report, recommend, or enable a decision), decision or action, source constraints, expected length, and output format. If a material dimension is missing, ask before authoring; otherwise state a reversible assumption and proceed.

Give every slide one narrative job and one primary claim. Use takeaway-style titles that state the point, not topic labels. Prefer a cumulative arc such as context → stakes → evidence → implication → decision/action. Open with purpose or tension, and close by resolving it with a recommendation, decision, application, or explicit implication.

## Default visual system

Use the design system in [design-system.md](references/design-system.md). Unless the user provides a brand or template:

- Use a 16:9 canvas, generous margins, an 8-point spacing rhythm, and a flat composition rather than a dashboard of cards.
- Keep the palette to 3–4 semantic colors: neutral background/ink, one primary color, and one accent. Use tints of the primary for secondary data. Never make color the sole encoding of meaning.
- Prefer Noto Sans JP for Japanese text, with a documented fallback if unavailable. Use at least 50 pt for the deck title, 35 pt for slide titles, 24 pt for subheads/callouts, and 16 pt for body text unless a supplied template overrides these values.
- Make hierarchy visible through scale, weight, position, and whitespace. Limit emphasis styles to two or three; do not mix multiple underline, color, and bold conventions.
- Prefer short lead text plus a diagram or chart in left/right blocks. Avoid long full-width paragraphs, decorative density, unexplained icons, and repeated visual noise.
- Use horizontal or vertical lines for accents and structure by default. Do not introduce diagonal lines as decoration; allow them only when they encode a necessary directional or quantitative relationship and that meaning is explicit.
- Use a section divider when a chapter changes. Show the overall structure or system early enough that a first-time reader can orient themselves.

## Diagram selection

Select the simplest diagram that makes the relationship easier to understand. Read [diagram-patterns.md](references/diagram-patterns.md) when choosing a structure.

- Use a process/flow for ordered steps, a hierarchy for levels, a comparison matrix for alternatives, a timeline for change over time, and a causal chain for drivers and outcomes.
- Use a system or network diagram only when relationships are essential. Add a legend for line, arrow, color, or node semantics; remove crossings and decorative connectors.
- Keep labels concise and place repeated dimensions in the same positions across comparison slides.
- Create connectors before nodes when using native PowerPoint shapes so edges remain behind labels and nodes. Use native shapes for simple diagrams, Graphviz for complex relational graphs, and image generation only for aesthetic or illustrative visuals.
- Export standalone diagrams as SVG when editability and sharp scaling matter; also export PNG when a raster handoff is needed. Keep diagram source or generation instructions beside the final asset when the project permits it.

## Production workflow

1. **Inventory inputs.** Extract claims, numbers, decisions, examples, and sources. Separate verified facts, assumptions, and placeholders. Never invent data, quotes, or outcomes.
2. **Create the storyboard.** For each slide record the narrative job, takeaway title, evidence, visual form, and source note. Keep the title slide minimal and put detail into later slides or appendix.
3. **Set tokens.** Define canvas, margins, typography, palette, line weights, chart rules, footer/page marker, and emphasis rules once. Apply them consistently.
4. **Build the deck.** In Codex, follow the local Presentations skill and use `@oai/artifact-tool` for PPTX authoring when available. In Claude Code, preserve the same content model and design tokens, using the project’s compatible PPTX/Slides generator. Do not use `python-pptx` or Python to draw visual assets when the presentation runtime provides a supported authoring route.
5. **Create supporting figures.** Produce only figures that materially clarify the story. Name them predictably, for example `figure-01-process.svg` and `figure-01-process.png`; avoid reusing a decorative image more than once unless it is a background.
6. **Add provenance.** Put `[Sources]` blocks in speaker notes for externally sourced claims and assets. Keep a source ledger for URLs, access dates, and the slide/figure that uses each source.
7. **Render and inspect.** Render every slide to PNG, inspect each slide at full size, then inspect a contact sheet for narrative flow. Run the available slide overflow/overlap checker. Fix clipping, unintended overlap, wrapping, unreadable labels, broken connectors, inconsistent margins, and data/axis mismatches before delivery.
8. **Deliver cleanly.** Return the final editable PPTX and requested standalone figures. Do not expose scratch plans, temporary files, or internal production notes unless asked.

## Quality gates

Reject or revise a slide when any of the following is true:

- The title does not express the slide’s conclusion or the slide has more than one competing claim.
- A reader must decode undocumented color, line, arrow, or icon semantics.
- Text was shrunk to fit instead of being shortened or moved to another slide.
- A diagram is more complex than the relationship it explains.
- A comparison uses different scales, positions, or formats without a clear reason.
- Sources are missing for non-trivial external claims or assets.
- Rendering reveals overlap, clipping, unexpected wrapping, low contrast, blurry imagery, or a broken visual rhythm.

## Cross-tool handoff

Keep the storyboard, design tokens, source ledger, and figure names in project-local files that both Codex and Claude Code can read. Keep tool-specific commands in the project’s existing agent instructions; keep this skill focused on communication, visual rules, and QA. When a user supplies a template, brand guide, or reference deck, preserve its explicit constraints over these defaults and inspect the resulting slides rather than assuming fidelity.

## References

- [design-system.md](references/design-system.md): Goodpatch-like visual tokens and slide composition rules.
- [diagram-patterns.md](references/diagram-patterns.md): Diagram choice, semantics, and reusable layout patterns.
- [workflow-qa.md](references/workflow-qa.md): Storyboard, provenance, rendering, and handoff checklist.
