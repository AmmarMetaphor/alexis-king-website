# Alexis King — Bonanza-Inspired Website Mock

A static HTML/CSS/JS prototype for Alexis King, intended for:
1. local development with Claude Code,
2. version control on GitHub,
3. review via Netlify,
4. final recreation in HighLevel (GoHighLevel).

## Why this stack
Plain HTML/CSS/JS keeps the mock fast, portable, and easy to translate into HighLevel sections and Custom CSS. No framework or build tooling is required.

## Local preview
You can open `index.html` directly, or run a tiny local server:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080`.

## Claude Code setup
Install Claude Code using Anthropic's current official instructions, then in this project folder run:

```bash
claude
```

Start by asking Claude to read `CLAUDE.md`, `content/site-copy.md`, `index.html`, and `styles.css` before editing.

### Master Claude prompt
Paste this into Claude Code:

```text
Read CLAUDE.md and content/site-copy.md completely before editing anything.

We are building an Alexis King website mock for Netlify, with final migration into HighLevel. Use https://bonanza-events.webflow.io/ only as a visual-rhythm reference: oversized editorial typography, high whitespace, modular image cards, event-card rhythm, proof/stat blocks, strong full-width statements, FAQ, and contact finish. Do not copy its source code, exact layout, wording, branding, or assets.

Preserve Alexis's locked positioning:
- change-readiness expert / keynote speaker for rapid disruptive workplace change, especially in the age of AI
- Career Ninja Mindset®
- canonical 3 Ps = Prioritize, Practice, Persistence
- primary buyer = event planners, conference/association leaders, HR/L&D leaders
- secondary user = mid-career professionals, people managers, emerging senior leaders

Voice: direct, practical, human, specific. Remove generic AI copy and motivational filler. Do not invent proof, testimonials, statistics, client names, awards, event details, or prices. Keep bracketed placeholders when approval is missing.

Technical constraints:
- semantic HTML
- CSS variables for all brand tokens
- minimal vanilla JS
- responsive at 1440/1024/768/390 widths
- accessible keyboard states and reduced-motion support
- no external JS libraries
- no framework unless I explicitly approve it
- keep anything that will later move to HighLevel simple and self-contained

First task:
1. Audit the existing homepage against this brief.
2. List the five highest-impact improvements.
3. Implement them.
4. Do not change factual claims.
5. Summarize exactly what files changed.
```

### Claude prompt: make the page feel more like the reference without cloning it

```text
Keep all approved copy and facts intact. Refine only visual hierarchy and interaction so the page feels more editorial and event-driven, inspired by the Bonanza reference:
- bolder oversized type
- more asymmetrical image composition
- stronger alternation between white space and full-bleed color
- simpler card borders
- more kinetic but subtle scroll motion
- clearer dual conversion paths: Book Alexis / Take Assessment

Do not add gratuitous gradients, glassmorphism, floating blobs, fake statistics, or generic AI imagery. Use Alexis's indigo/teal brand language and real stage photography. Keep the site professional enough for an event planner to forward internally.
```

### Claude prompt: mobile QA

```text
Audit the site at 390px, 768px, 1024px, and 1440px widths. Fix:
- horizontal overflow
- cut-off headings
- tiny tap targets
- unreadable image overlays
- excessive mobile whitespace
- unstable sticky nav
- FAQ interaction
- reduced-motion behavior
Do not change approved copy while doing responsive fixes.
```

### Claude prompt: HighLevel migration prep

```text
Prepare this mock for manual migration into HighLevel Site Builder.
Create a file named HIGHLEVEL-MIGRATION.md that maps every homepage section to:
- HighLevel section/row/column structure
- native element types to use
- CSS classes to assign
- CSS that should go in page-level Custom CSS
- which components should become Universal Sections or Universal Elements
- which elements should be native HighLevel forms/calendars/QR codes rather than custom HTML
- any JavaScript that should be removed or simplified for HighLevel
Do not rewrite the site itself in this step.
```

## GitHub
From the project directory:

```bash
git init
git add .
git commit -m "Initial Alexis King website mock"
```

Then create an empty GitHub repository and connect it:

```bash
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/alexis-king-site.git
git push -u origin main
```

## Netlify
This is a static site. Connect the GitHub repository in Netlify and deploy with:
- Build command: leave blank
- Publish directory: `.`

`netlify.toml` is already included.

## HighLevel migration strategy
Do not try to force the whole final site into one giant Code element. Rebuild the approved design using HighLevel's native sections/rows/columns and reusable elements, then use Custom CSS for the branded visual system and only small custom-code blocks where necessary.

Recommended HighLevel architecture:
- Website = public brochure / speaker site
- Funnel = assessment → results → 48-hour offer → thank-you
- Native forms / surveys / quiz tools for lead capture and assessment where practical
- HighLevel workflow automations for tags, nurture, offer expiry logic, and follow-up

## Before client-facing review
- Add the real transparent logos.
- Add real approved stage photos.
- Add the approved speaker reel embed.
- Replace testimonial placeholders with exact approved quotes.
- Replace approximate CSS colors with exact brand-guide values.
- Confirm final keynote titles and assessment outcome logic.
