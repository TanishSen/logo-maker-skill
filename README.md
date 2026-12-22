# logo-maker-skill

An open-source agent skill that designs logos from a plain-language company description.

Describe the business (name, what it does, audience, tone) and get 3 distinct SVG logo concepts, a preview page, then a full variation set (primary, stacked, icon, mono, on-dark) and a small brand sheet.

## Example

Made from the prompt under [Use](#use):

![Saigon Brew: a coffee bean split by a river-shaped curve, shown as a logo on light and dark, a round badge and an "sb" app icon](examples/saigon-brew/overview.svg)

All the files are in [examples/saigon-brew](examples/saigon-brew): the three concepts, then the first one as a finished set (primary, which is horizontal, then stacked, icon, black, white and on dark). Saigon Brew is a made-up company, and the lettering is [Poppins](https://fonts.google.com/specimen/Poppins) turned into shapes, so no font is needed.

## Install

Copy the skill folder into your skills directory:

```bash
git clone https://github.com/TanishSen/logo-maker-skill.git
cp -r logo-maker-skill/skills/logo-maker ~/.claude/skills/
```

Or install just this skill without cloning:

```bash
npx degit TanishSen/logo-maker-skill/skills/logo-maker ~/.claude/skills/logo-maker
```

## Use

> Design a logo for Saigon Brew, a specialty coffee roaster in Ho Chi Minh City. Warm, craft, modern. Customers are 22-35 urban professionals.

Or invoke it directly with `/logo-maker`.

## What you get

- 3 concepts: symbol + wordmark, lettermark/wordmark, emblem/abstract mark
- `preview.html` with light/dark backgrounds and 16/32/64px tests
- Final set: primary, stacked, icon, mono black/white, on-dark SVGs, plus a horizontal one if the primary is not
- `brand-sheet.html`: palette, typography, clear space, minimum size, do/don't

## Not included

Trademark search, font licensing, print-ready CMYK/PDF. Check trademarks before commercial use.

## Contributing

PRs welcome: new industry metaphor sets, palette guidance, style presets, or export steps.

## License

MIT
