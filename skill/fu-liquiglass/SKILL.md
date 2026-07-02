---
name: fu-liquiglass
description: Design, build, audit, redesign, or refine existing frontend websites and web applications with a polished Apple-inspired liquid-glass visual system. Use when Codex is asked to improve an existing UI without changing its product identity, fix inconsistent spacing or hierarchy, refine navigation, dashboards, tables, forms, cards, overlays, responsive behavior, or accessibility, or create translucent navigation, glass menus, refractive surfaces, edge highlights, layered blur, hover expansion, and premium responsive glass UI.
---

# FU—Liquiglass

Create restrained liquid-glass interfaces that stay readable, responsive, accessible, and fast. Treat glass as a system of background, tint, blur, border, highlight, shadow, and motion—not as a single CSS property.

## Workflow

1. Inspect the existing stack, routes, layout, components, design tokens, breakpoints, and user-authored changes. Run the current page before editing when possible.
2. Play back the visual brief in one compact sentence. Infer missing details when the request is clear; ask only when a decision materially changes the product.
3. Identify the highest-impact UI problems first: hierarchy, alignment, spacing, typography, contrast, navigation, responsive behavior, then material effects.
4. Preserve the current framework, product structure, content, brand character, and working behavior unless replacement is requested. Avoid adding a UI library for an effect that CSS can provide.
5. Establish a calm background before tuning glass. Use broad tonal regions, depth, and a clear focal area; avoid high-frequency detail directly behind text.
6. Reuse existing tokens when sound; otherwise define a small compatible token layer and one shared liquid-glass surface primitive.
7. Apply glass selectively to navigation, controls, cards, overlays, and focal actions. Keep dense content, tables, forms, and long reading surfaces simpler and more opaque.
8. Add pointer, keyboard, touch, reduced-motion, forced-colors, and browser fallbacks.
9. Run project checks, inspect desktop and mobile screenshots, and iterate until text, edges, alignment, layering, and motion remain clear.

## Existing frontend refinement mode

When improving an existing page, treat the task as a controlled visual refactor rather than a replacement:

1. Capture or inspect the current desktop and mobile states before editing.
2. Preserve routes, data flow, business logic, semantic structure, and stable component APIs.
3. Keep recognizable brand colors and content unless the user explicitly asks for a new direction.
4. Fix structural problems before styling details: container width, grid, alignment, spacing rhythm, typography scale, and responsive collapse.
5. Map repeated values into tokens instead of scattering one-off colors, shadows, radii, and blur values.
6. Upgrade shared primitives first so navigation, buttons, cards, inputs, and overlays remain consistent.
7. Compare before and after at equivalent viewport sizes. Verify that polish did not reduce information density, scanability, or task speed.

Do not rewrite a functioning application into a different framework, replace real content with placeholder copy, or redesign every component merely to make the change look larger.

## Product UI and data-dense surfaces

For dashboards, finance systems, admin panels, analytics products, CRM, and other data-heavy interfaces:

- Use glass to establish chrome and elevation: navigation, sidebars, toolbars, filters, floating actions, and modal shells.
- Prefer solid or dense surfaces for tables, forms, charts, transaction lists, and critical values.
- Keep columns aligned, numeric values tabular, headers persistent where useful, and status meaning available beyond color alone.
- Preserve compact information density; do not inflate every row into a large floating card.
- Reduce decoration around warnings, balances, totals, and irreversible actions so meaning stays immediate.
- Let charts use restrained color and accurate hover or focus values; avoid glow that obscures marks.

## Load references selectively

- Read [references/visual-system.md](references/visual-system.md) before choosing background, opacity, hierarchy, or motion.
- Read [references/implementation.md](references/implementation.md) when implementing CSS, SVG refraction, React behavior, or fallbacks.
- Read [references/qa-checklist.md](references/qa-checklist.md) before final verification.
- Reuse [assets/demo](assets/demo) when a lightweight standalone starter or visual reference is useful.
  Use `assets/demo/before-after.html` when a public before/after showcase is needed.
  Use `assets/demo/ai-slop.html` when an intentionally flawed AI-generated baseline is useful for optimization demos.
- Run `node scripts/liquiglass-audit.mjs <project-path>` for a static implementation audit. Add `--strict` when missing production safeguards should fail the command.

## Build the surface primitive

Use a shared class or component with these conceptual layers:

1. Translucent tint establishes local contrast.
2. `backdrop-filter` blurs and saturates content behind the surface.
3. A one-pixel translucent border separates the glass from similar tones.
4. A pseudo-element supplies a directional specular highlight.
5. A restrained outer shadow establishes elevation.
6. An optional inner shadow gives the edge physical thickness.

Start from tokens rather than hardcoded values:

```css
:root {
  --lg-tint: rgb(255 255 255 / 0.14);
  --lg-tint-strong: rgb(255 255 255 / 0.22);
  --lg-border: rgb(255 255 255 / 0.34);
  --lg-highlight: rgb(255 255 255 / 0.58);
  --lg-shadow: 0 18px 50px rgb(15 23 42 / 0.18);
  --lg-blur: 22px;
  --lg-saturation: 145%;
  --lg-radius: 24px;
}
```

Tune tokens against the actual background. Do not increase blur automatically when readability is poor; first simplify the background, strengthen tint, or adjust text color.

## Interaction rules

- Open desktop menus on pointer hover and keyboard focus; also support click.
- Open mobile menus by explicit tap. Never depend on hover below the mobile breakpoint.
- Keep movement short and quiet: typically 160–320 ms with deceleration.
- Animate opacity and transform when possible. Avoid animating blur continuously on large surfaces.
- Use `:focus-visible`, Escape-to-close, outside-click handling, correct ARIA state, and at least 44 px touch targets.
- Respect `prefers-reduced-motion`; remove expansion travel and decorative background motion.

## Refraction policy

Use ordinary backdrop blur as the baseline. Add SVG displacement, masks, or WebGL only when the request explicitly needs visible refraction and the page can afford the complexity.

For enhanced refraction:

- Restrict displacement to compact, high-value surfaces.
- Keep text in a non-displaced foreground layer.
- Provide a static glass fallback.
- Disable or simplify the effect on reduced-motion, low-power, and unsupported environments.

## Quality bar

- Preserve readable contrast over every background state.
- Keep glass opacity and blur consistent by elevation level.
- Avoid glass-on-glass stacks unless the hierarchy remains obvious.
- Prevent clipped dropdown shadows and backdrop filters.
- Verify Safari-compatible `-webkit-backdrop-filter`.
- Never copy Apple logos, product imagery, proprietary typefaces, or protected page content. Reproduce interaction and material principles with original assets.
- Do not call the result complete until the build passes and desktop/mobile visual checks show no overflow, illegible text, broken focus, or abrupt motion.
