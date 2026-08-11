# Alexis King Website Mock — Claude Code Project Brief

## Objective
Build a polished, responsive website mock for Alexis King that borrows the **visual rhythm** of the Bonanza Events Webflow reference (oversized typography, editorial whitespace, modular cards, image-led sections, proof grids, FAQ, strong contact finish) without copying its source code, copy, or assets.

The final production platform will be HighLevel (GoHighLevel). This repo is the design/content prototype to be reviewed on Netlify first.

## Locked positioning
- Alexis King = change-readiness expert / keynote speaker helping leaders and professionals navigate rapid, disruptive change, especially in the age of AI.
- Primary promise: people stay engaged, visible, and driving results instead of falling behind.
- Signature system: Career Ninja Mindset®.
- Canonical 3 Ps: **Prioritize, Practice, Persistence**. Never use "Patience" in place of Practice.
- Primary buyer: event planners, conference/association leaders, HR/L&D leaders.
- Secondary user: ambitious mid-career professionals, people managers, emerging senior leaders.

## Voice rules
- Direct, useful, specific, warm.
- Structured logic, not vague inspiration.
- No "unlock your potential", "thrive in today's fast-paced world", "journey", "empower", "transformative experience", or empty AI-era clichés.
- No invented statistics, client names, testimonials, keynote titles, event outcomes, fees, or awards.
- If source information is missing, use a visible bracketed placeholder.
- Prefer verbs and concrete consequences.
- Short paragraphs. Strong scannability.

## Credibility / compliance
Approved proof:
- Amazon #1 Best-Selling Author
- MBA
- CPTD®
- 20+ years in talent development
- Selected stages: Twin Cities SHRM, ATD, Indiana HIMA 2026 Annual Meeting, IEEE Women in Engineering Leadership Conference, DisruptHR Knoxville, InvestHer Chicago
- Upcoming: HR Nebraska (Aug 28, 2026, ~600), MidwestCon 2026 (Sept 9–11, ~800), IGNITE Summit (Nov 5–7, ~700)
- Alexis is employed by LinkedIn/Microsoft and works in L&D. State this only as biography/credential. Do not promote or recommend LinkedIn or Microsoft products. Do not imply endorsement.

## Brand rules from supplied logo guide
- Primary Alexis King mark: Invincible Indigo on white/light low-texture backgrounds.
- Inverted personal logo: all-white version on dark imagery/solid dark fields; preserve clear space.
- Career Ninja Mindset® mark: teal wordmark on white/light; white inverted version on dark.
- Combined logo: use on light/neutral backgrounds with balanced scale and clear separation; do not recolor or rearrange.
- Brand stamp: use sparingly as an authenticity/seal device; not body-copy decoration. Avoid tiny usage.
- Exact typefaces and hex colors have NOT been provided in this repo. Current CSS colors are approximations taken visually from supplied screenshots. Replace them once exact values are supplied.

## Asset filenames expected
Place approved client assets in `/assets` using these names, or update the HTML references:
- alexis-king-primary.png
- alexis-king-inverted.png
- career-ninja-primary.png
- career-ninja-inverted.png
- career-ninja-stamp.png
- stage-hero-1.jpg
- stage-hero-2.jpg
- stage-feature.jpg
- career-ninja-book-cover.jpg
- alexis-king-speaker-kit.pdf

## Homepage conversion paths
1. Event planner path: **Book Alexis to Speak / Check Availability / Speaker Kit / Reel**
2. Audience path: **Take the 3-Minute Change-Readiness Assessment** → result → course / nurture flow in HighLevel

## Required homepage sections
1. Announcement ticker / upcoming stages
2. Sticky header
3. Oversized hero with one clear change-readiness claim + dual CTA
4. Upcoming speaking appearances
5. Problem / point of view
6. Career Ninja Mindset® 3 Ps
7. Full-width keynote statement
8. Proof / credibility grid
9. Selected stages / logo wall
10. Speaker reel
11. Book spotlight
12. Assessment CTA
13. Approved testimonials (use placeholders until exact copy supplied)
14. Event planner FAQ
15. Booking/contact form
16. Footer

## Supporting pages to build after homepage approval
- /speaking.html
- /about.html
- /career-ninja-mindset.html
- /assessment.html
- /books-resources.html
- /media.html
- /contact.html

## Technical requirements
- Plain semantic HTML, CSS, and minimal vanilla JS unless the owner explicitly chooses a framework.
- Mobile-first responsive behavior and keyboard accessibility.
- Respect `prefers-reduced-motion`.
- No third-party JS dependencies for decorative effects.
- Keep design tokens at the top of `styles.css` so they can be copied into HighLevel Custom CSS later.
- Do not add forms that actually submit until HighLevel embed/action is supplied.
- Avoid clever DOM hacks that will be difficult to reproduce in HighLevel.

## Definition of done for mock
- Looks intentional on 1440px, 1024px, 768px, and 390px widths.
- No horizontal overflow.
- All navigation anchors work.
- No generic placeholder stock copy.
- No fabricated proof.
- Missing client assets/content are obvious bracketed placeholders, not silent inventions.
