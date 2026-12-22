# AIRI Brand Kit

The visual identity of the MIT AI Risk Initiative (AIRI): logo, icon, colours and font, with ready-made files for each tool and a Claude skill that applies them. Use it for all AIRI work, including the AI Risk Repository and the AI Risk Index.

## Seven hard rules, and defaults for the rest

The kit is a starting point. These rules always hold:

1. Use the logo files as they are: never redrawn, recoloured, stretched or merged with another mark. There is one AIRI logo for all products.
2. AIRI red is `#A32035`, taken from the theme, the template or the token. Never approximate it, and never add a red from outside the kit.
3. Figtree for all text, with the fallback stack Figtree, Arial, sans-serif. Code may use the monospace stack.
4. Text meets WCAG AA contrast: 4.5 to 1, or 3 to 1 for large text.
5. Colour never carries meaning alone. A status colour comes with a word or an icon.
6. In data, red never means good, and a red scale never shows a neutral amount.
7. Nothing flashes more than three times a second, and every video has captions.

Everything else is a default: palettes for data, type sizes, spacing, layouts, chart conventions, motion. Follow a default unless someone on the team asks for something different. A little drift is fine. Where the kit says nothing, reuse the closest pattern it already has, or pick the plainest option. [skill/BRAND.md](skill/BRAND.md) section 2 has the detail.

## Start here

- **See the brand:** open [guide/index.html](guide/index.html) in a browser. It shows the logo, icon, font, palette, chart colours and the MIT FutureTech parent logo on one page, with download links.
- **Get a starting file for your tool:** [skill/templates/](skill/templates/README.md) has theme colours and fonts for PowerPoint and Word, set-up steps for Google Slides, Sheets and Docs, palette files for CSS, Tailwind, matplotlib, Plotly, R and LaTeX, and a [video template](skill/templates/video/README.md).
- **Get the logo files:** [skill/logos/initiative/](skill/logos/initiative/) has the AIRI icon and horizontal logo as SVG and PNG. [skill/logos/futuretech/](skill/logos/futuretech/) has the FutureTech logo for co-branded materials. [skill/logos/logo-temp/](skill/logos/logo-temp/) has a temporary version, used only on request.
- **Read the full spec:** [skill/BRAND.md](skill/BRAND.md) covers colour (including charts, status and dark mode), type sizes, logo rules, and a section for each medium: slides, documents, website, interactive tools, papers and Claude artifacts. It also sets motion and video rules.
- **Ask a question or propose a change:** open a [GitHub issue](https://github.com/MIT-FutureTech/airi-brand/issues). See [CONTRIBUTING.md](CONTRIBUTING.md).

## Logo variants

Every logo comes in four colour variants:

| File | Use on |
|------|--------|
| default / `-on-light` | White or light backgrounds (red logo, transparent background) |
| `-on-dark` | Dark backgrounds (white logo, transparent background) |
| `-on-red` | Anywhere you need a self-contained logo (white logo on brand red) |

## Using the brand with Claude

In Claude.ai, upload [airi-brand-skill.zip](airi-brand-skill.zip) as a skill or project file. Claude will apply AIRI branding to HTML, charts, slides and other visual output.

In Claude Code, the `skill/` folder works as a skill on its own. Link it into your skills folder:

```bash
# For all your projects
ln -s /path/to/airi-brand/skill ~/.claude/skills/airi-brand

# For one project
ln -s /path/to/airi-brand/skill .claude/skills/airi-brand
```

Claude Code picks it up when you mention AIRI, the Repository or the Index. You can also run `/airi-brand`.

## What's in the repo

| Path | What it is |
|------|------------|
| `skill/` | The brand kit itself: `BRAND.md` (spec), `SKILL.md` (Claude skill entry point), `tokens.json` (every value), `brand.css` (CSS custom properties), `templates/` (a starting file per tool), `CHANGEOVER.md` and `tools/brand_scan.py` (check existing work against the kit), `logos/` |
| `guide/` | The one-page visual guide. `guide/logos` and `guide/brand.css` link back into `skill/` |
| `airi-brand-skill.zip` | `skill/` packaged for upload to Claude.ai |
| `dev/build-kit/` | `build.py` generates `brand.css`, the templates and the guide from `tokens.json`, and checks that everything agrees |
| `dev/logo-builder/` | The Python script that generates the AIRI logo files (see its README) |
| `legacy/logos/` | Retired Index and Repository logos. Don't use them for new work |
