# DESIGN.md: athirahrozlan.com

Design direction for my portfolio site. Every choice has a one-line reason.

## Design read

Personal portfolio for two audiences: recruiters hiring for data and software roles (aviation and ESG companies in particular), and Malaysian SMEs looking for a freelancer.
Visual language: a calm, professional base with bold touches on the project cards and the main actions.

Dial: ENERGY 2 / RHYTHM 2 / MOTION 1

- **ENERGY 2:** a recruiter should trust it at a glance, and a client should still remember it.
- **RHYTHM 2:** the sections stay consistent so the page is easy to scan, with a few deliberate breaks (the project gallery, the contact box).
- **MOTION 1:** hover states only. Nobody should have to wait for animations to read a CV.

## Colour

Core palette: 2 colours + 1 accent. Neutrals don't count.

| Role | Value | Reason |
|---|---|---|
| Navy (core) | `#131B2A` | Header, logo, card outline and shadow. A serious, trustworthy base that ties every page element to the "ar" mark. |
| Off-white (background) | `#FAFAF8` | A warm off-white, softer than pure white for long reading. |
| Text | `#1B2433` headings, `#4A5568` body, `#5F6B7E` small labels | Every text colour passes WCAG AA (4.5:1). The small labels had failed at 3.7:1. |
| Accent | `#0369A1` | One blue for links and the role line. It replaces `#0EA5E9`, which failed contrast at 2.65:1. |

Status colours are functional, not decorative:

| Status | Colour pair | Contrast | Reason |
|---|---|---|---|
| In progress | `#B45309` on `#FEF3C7` | 4.5:1 | Amber means work that isn't finished yet. |
| Completed | `#047857` on `#D1FAE5` | 4.8:1 | Green means done. |

The WhatsApp button keeps the WhatsApp green `#25D366` so people recognise it at once. Its text is navy (8.7:1), because white text failed at 2:1.

## Typography

| Use | Typeface | Reason |
|---|---|---|
| Headings, body and labels | Inter 450–800 | One font for the whole site, including the case study (changed 5 Dec 2026). Body text at weight 450 in `#334155` so it never looks thin; headings at 800 with tight spacing. |
| Monospace | None | Removed. Monospace labels were decoration ("terminal look"), not code. |

- Labels are in sentence case with normal letter spacing. No wide-tracked UPPERCASE labels.
- **Sizes (4 Dec 2026):** body text 16px; small labels, tags, chips and footer at least 14px. No italic meta lines: the "made in" line is plain text, for example `Laravel & MySQL · 2026 · Freelance`.
- **Reason:** few text sizes and a clear jump between heading and body read cleaner than many small grey labels.

## Layout (5 Dec 2026, design A)

- **Header and hero are white.** The hero is left aligned: "Hello, I'm Tira" in accent blue, then a large headline, a short intro, two status badges and two buttons.
- **Proof card** on the right of the hero (below the buttons on phones): name, role, location, then three facts: 3+ yrs, 40,063 emails, 1 paper.
- **Section titles** are left aligned in title case, with a dot + line underneath.
- **About Me photo:** upload `img/about-photo.jpg` (square, at least 700×700). Until it exists, the navy "ar" tile shows instead.
- **Download CV button:** upload `cv/Athirah-Rozlan-CV.pdf`. The button appears by itself and replaces "Work with me" in the hero.

## Shape and depth

- **Project cards (changed 4 Dec 2026):** a thin 1px light grey border (`#D9DEE6`) with a soft, blurred shadow, so the card lifts off the page without looking heavy. On hover it rises 3px. The old hard navy offset shadow was dropped because it made the page look busy.
  - In-progress cards use a thin amber border so unfinished work still stands out.
- **WhatsApp button:** keeps the hard navy offset shadow. It is the one bold element, because it is the main action.
- **Case-study key numbers** (29 Nov 2026, my choice): a clear border and a soft, light shadow so they lift slightly off the page. The same soft lift as the project cards. It is also used on the "How I work" step cards on the homepage.
  - Every other element is flat. Not everything floats.
- **Radius:** cards 18px, buttons 10px, status badges and project filters fully round.
- **Project filter (4 Dec 2026):** wrapping pills instead of a dark scrolling bar, so every category is visible at once. Short labels on phones (All, Web, Analytics, Data Eng, Data Science) so they fit in two rows. The active pill is navy.

## Components

- **Status badge:** real status only ("In progress" or "Completed"). There is no pulsing dot; the colour and the word already say it.
- **Arrows:** `↗` only on links that leave the site (GitHub, LinkedIn, the paper, certificates), so people know a new tab opens. No decorative `→`.
- **Project thumbnails:** real screenshots when available. Until then, each illustration is labelled **"Illustration"** and contains no invented numbers.
- **Buttons and links:** specific wording that says what happens ("See my projects", "WhatsApp me"). No "Learn more" or "Get started".

## Accessibility (non-negotiable)

- All text passes WCAG AA contrast.
- Every link and button shows a clear focus outline when using the keyboard (Tab): 2px navy outline, offset 3px.
- `cursor: pointer` on every interactive element.
- No continuous animation. Hover movement switches off under `prefers-reduced-motion`.

## Copy

- No em dashes. Commas, full stops or brackets instead.
- No buzzwords ("seamless", "cutting-edge", "passionate").
- Facts with evidence: the published paper, certificates, real project names. No invented statistics.

## Dark amber theme (5 Dec 2026)

The whole site, including the case study, now uses one dark theme. There is no light mode and no theme switch, so the page never jumps between white and dark.

- **Colours:** page `#030D18`; cards `#0E1C2E` to `#0A1726` with a thin amber border (`rgba(210,158,94,.38)`); headings `#F1F3F6`; body text `#AEB8C6`; muted `#8592A5`; accent muted amber `#D29E5E` (toned down twice on 5 Dec, from `#F0A441` then `#E2A552`, so large headings stay calm on the dark navy); page background is a gentle gradient: navy `#081A2E` at the top to `#030D18`, with a soft blue glow top right.
- **Inspiration:** the comfort of LEJIEND's dark pages (one surface, soft off-white text, cards lifted by a thin warm border). The accent is amber, not their gold, and none of their decorations (light arcs, moving text) are used.
- **Buttons:** flat amber, no gradient. No small uppercase labels above section titles.
- **Headline:** "I've built the systems. Now I'm learning what their data can tell us." Modest on purpose, in my own voice.
- **Still to do:** real project screenshots in place of the "Illustration" thumbnails. (About Me photo added 6 Dec 2026: LIMA'23, square 1000x1000.)
- **Background pattern (home page):** faint circuit traces in the top right (right-angle lines with small square nodes, a few in amber), fading out towards the bottom. Chosen because it hints at systems and IoT; a plain grid was avoided because it looks like LEJIEND, and scattered dots looked like stars.
- **Proof card highlight (6 Dec 2026):** the three numbers use a bright cyan-to-blue gradient (`#7DF3FF` to `#3BA4FF`) at 33px, with a matching thin border on the card. Cyan is the brightest colour on the dark navy and sits opposite the amber, so the numbers are the second thing a recruiter sees after the headline.
- **Desktop sizing (6 Dec 2026):** on screens 1100px and wider the page is 1240px wide and type is larger (headline up to 68px, intro 21px, proof numbers 38px). Phones keep their own sizes.
- **Hero buttons:** lift 3px with a soft shadow on hover (turned off for people who prefer reduced motion).
- **Logo "ar" (6 Dec 2026):** always the original brand tile: navy `#131B2A`, white "a" `#E6EBF2`, sky blue "r" `#38BDF8`, thin blue border. Same everywhere (header, proof card, favicon, case study, share images) because it is already used on quotations. Do not recolour it to amber.
