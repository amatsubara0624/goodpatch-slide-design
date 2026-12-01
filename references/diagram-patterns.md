# Diagram patterns

Choose one pattern based on the relationship the audience must understand. Do not add a diagram merely to decorate a slide.

## Pattern selection

| Audience question | Pattern | Default reading direction |
|---|---|---|
| What happens first, next, and last? | Process flow | Left to right |
| What belongs under what? | Hierarchy/tree | Top to bottom |
| How do options differ? | Comparison matrix | Left to right, row by row |
| What changed and when? | Timeline | Left to right |
| What causes the outcome? | Causal chain | Drivers to outcome |
| What connects to what? | System/network | Grouped zones with a legend |
| What is the relationship between two dimensions? | 2×2 or quadrant | Explain both axes |

## Construction rules

1. Write the diagram’s one-sentence takeaway before drawing it.
2. Identify entities, actions, dimensions, and directionality. Remove any item that does not support the takeaway.
3. Use one visual grammar: rectangles for entities, arrows for direction, dotted lines for optional or indirect relationships, and a light fill for the focal state.
4. Keep labels short. Put definitions, exceptions, and source notes outside the main diagram.
5. Place connectors before nodes in native PowerPoint diagrams; route them orthogonally and keep them behind labels.
6. Add a legend when line styles, colors, or symbols carry meaning. If a legend is longer than the diagram, simplify the diagram.
7. For a complex network, group nodes into a few labeled zones and use Graphviz or another layout engine. For an illustrative or atmospheric visual, use image generation, then check legibility and crop at final slide size.

## Reusable compositions

### Process

Use 3–6 stages, one verb per stage, and a single prominent arrow direction. Put the result or decision at the far right. If there are branches, show only decision-critical branches and move edge cases to notes or an appendix.

### Comparison

Keep the compared dimensions identical across columns. Use one accent to identify the recommended or focal option; do not color every cell. If numerical scales differ, separate the charts rather than implying a false direct comparison.

### System map

Use 3–5 zones. Put the user, trigger, or input on the left/top and the outcome on the right/bottom. Use a legend and explicit boundaries. Avoid a hairball of arrows; collapse repeated interactions into one labeled connector.

### Causal chain

Use short driver labels, show direction with arrows, and reserve the accent for the intervention or outcome. Distinguish correlation from causation in the copy; do not imply causality from a descriptive chart alone.

## Standalone export

Export an SVG when the figure should remain sharp and editable, and a PNG at the intended use resolution for handoff or embedding. Use stable names such as `figure-02-causal-chain.svg`. Keep text as text in SVG where possible, and confirm that fonts, Japanese glyphs, and line joins render correctly in the target viewer.
