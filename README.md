# FU—Liquiglass

An open-source Codex skill for turning existing websites and new frontends into polished, Apple-inspired liquid-glass experiences.

It helps Codex design and implement:

- translucent navigation and menus;
- background blur, refraction, tint, and edge highlights;
- restrained hover and expansion motion;
- responsive desktop and mobile interaction;
- keyboard, reduced-motion, forced-colors, and browser fallbacks;
- visual and performance QA instead of “just add `backdrop-filter`”.

## Install

Clone this repository, then copy the skill folder into your Codex skills directory:

```bash
git clone https://github.com/gerrywrittenhousea76-design/fu-liquiglass-skill.git
cp -R fu-liquiglass-skill/skill/fu-liquiglass ~/.codex/skills/
```

Restart Codex if the skill does not appear immediately.

## Use

Invoke it explicitly:

```text
Use $fu-liquiglass to redesign this navigation as a responsive liquid-glass interface.
```

Or ask naturally:

```text
Make this website feel like a restrained Apple-inspired product page with translucent glass
navigation, edge highlights, background depth, hover expansion, and a mobile layout.
```

## Included

```text
skill/fu-liquiglass/
├── SKILL.md
├── agents/openai.yaml
├── assets/demo/
├── references/
└── scripts/liquiglass-audit.mjs
```

Open `skill/fu-liquiglass/assets/demo/index.html` to view the dependency-free demo.

Run the audit against a frontend:

```bash
node skill/fu-liquiglass/scripts/liquiglass-audit.mjs /path/to/project
node skill/fu-liquiglass/scripts/liquiglass-audit.mjs /path/to/project --strict
```

## Design position

FU—Liquiglass reproduces material, interaction, hierarchy, and motion principles with original
code and assets. It does not include Apple logos, proprietary imagery, or bundled Apple fonts.

## License

MIT
