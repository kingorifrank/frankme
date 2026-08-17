# Frank — Developer Portfolio

A minimal, black-and-white developer portfolio built with plain HTML, CSS
and JavaScript. No frameworks, no build step — open `index.html` in a
browser and it runs.

## File structure

```
portfolio/
├── index.html      → all page content and structure
├── styles.css       → every visual rule (colors, type, layout, animation)
├── script.js        → interactivity (nav, scroll reveal, typing effect)
├── working-on-it.html → standalone "coming soon" page for unfinished projects
├── assets/          → images used on the page
│   ├── frank-photo.jpg
│   ├── bomaly-landing.png
│   ├── bomaly-dashboard.png
│   ├── bsm-welcome.png
│   └── bsm-listings.png
└── README.md         → this file
```

All three code files must stay in the same folder — `index.html` links to
`styles.css` and `script.js` using relative paths, and the images are
loaded from `assets/`.

---

## index.html — structure

The page is built as a set of `<section>` blocks, top to bottom:

| Section | ID | What it is |
|---|---|---|
| `.grain` | — | A near-invisible noise texture layered over the whole page, purely decorative |
| `.nav` (`<header>`) | `#nav` | Fixed top bar: logo, nav links, "Say hello" button, mobile hamburger |
| `.hero` | `#top` | Big intro headline, animated role text, your photo, CTA buttons |
| `.marquee` | — | Scrolling ticker of your tech stack (decorative divider between hero and work) |
| `.work` | `#work` | Project list — currently Bomaly and BSM |
| `.about` | `#about` | Bio copy on the left, a 4-box stat grid on the right |
| `.skills` | `#skills` | Four columns: Languages, Backend, Frontend, Tooling |
| `.contact` | `#contact` | Dark, high-contrast closing section with email and social links |
| `.footer` | — | Copyright line and "back to top" link |

The `#nav` IDs (`#work`, `#about`, `#skills`, `#contact`) are what the nav
links jump to — if you rename a section's `id`, update the matching
`href="#..."` in the nav too.

### Editing content
Everything here is plain text/HTML you can edit directly:
- Swap `hello@frank.dev` and the `#` placeholders in `.contact-links` for
  your real GitHub / LinkedIn / X URLs.
- Each project is one `<article class="work-row">` block — copy/paste one
  to add a project, or delete one to remove it.
- The "View project" link on each row can point anywhere: an external URL
  (like Bomaly's Netlify link), or a local page like `working-on-it.html`
  for projects that aren't hosted yet. Both open in a new tab
  (`target="_blank"`).
- `working-on-it.html` is a small standalone page styled to match the
  site — swap its text if you want a different placeholder message once
  a project has its own real live link.
- `.work-shots` holds the two screenshots per project; each `<img>` needs
  a `src` pointing into `assets/` and a real `alt` description.

---

## styles.css — how it's organized

The file is split into labeled blocks (search for `====` to jump between
them):

**`:root` (Tokens)**
All colors, fonts, spacing and easing curves are defined once as CSS
variables at the top — e.g. `--ink`, `--paper`, `--line`, `--font-display`.
Change a value here and it updates everywhere. This is the fastest way to
retheme the whole site.

**Reveal-on-scroll (`.reveal`)**
Elements start invisible and slightly lowered; `script.js` adds an `.in`
class when they scroll into view, which this rule fades/slides in.

**Nav**
Fixed positioning, the blurred background that appears after scrolling
(`.nav.scrolled`), the underline-on-hover link effect, and the mobile
hamburger animation (`.nav-toggle` turning into an X).

**Hero**
`.hero-grid` splits the section into two columns (text + photo) on
desktop and stacks them on mobile. `.hero-photo-frame` is the bordered
box around your photo — the `filter: grayscale(100%)` on the `img` is
what keeps it monochrome even if you swap in a color photo later.

**Marquee**
An infinitely-looping horizontal scroll built with a CSS `@keyframes`
animation that shifts the duplicated text track left by 50%.

**Work**
`.work-row` is a 3-column grid (number / content / "view project" link).
Bomaly uses an image carousel (`.carousel`) — arrow buttons and dots that
appear on hover, auto-advancing every ~4 seconds, with swipe support on
touch. BSM still uses the simpler side-by-side `.work-shots` pair. Both
are grayscale by default and turn full-color on hover, matching the
site's black-and-white theme.

**About / Skills**
Straightforward grid layouts — a 2-column split for About, a 4-column
split for Skills, both collapsing to fewer columns on smaller screens.

**Contact / Footer**
The one dark section (`--inverse-bg`, `--inverse-fg` variables) — this is
the deliberate high-contrast moment against an otherwise all-white page.

**Media queries (bottom of file)**
Two breakpoints: `900px` (tablet — collapses grids, stacks the hero) and
`720px` / `520px` (mobile — hides the desktop nav in favor of the
hamburger menu, stacks screenshot pairs vertically).

---

## script.js — what it does

Three independent pieces, none of which depend on each other:

1. **Footer year** — sets the `©` year automatically so you never have to
   update it by hand.
2. **Nav behavior** — adds a background/blur to the nav bar once you
   scroll past 12px (`.scrolled` class), and toggles the mobile menu open
   / closed when the hamburger button is clicked.
3. **Scroll reveal** — uses `IntersectionObserver` to watch every element
   with a `.reveal` class; when one enters the viewport, it gets the `.in`
   class (which `styles.css` animates in) with a small staggered delay.
4. **Hero role typing effect** — a small state machine (`tick()`) that
   types out each string in the `roles` array, pauses, deletes it, and
   moves to the next. It automatically skips the animation and just shows
   the first role if the visitor's OS has "reduce motion" turned on.

To change the words that cycle in the hero, edit the `roles` array near
the bottom of the file:

```js
const roles = [
  'Java Developer',
  'Backend Engineer',
  'Frontend Developer',
  'Full-Stack Learner'
];
```

5. **Image carousels** — any element wrapped in `<div class="carousel" data-carousel>` automatically gets prev/next buttons, dot indicators,
   auto-advance, and swipe support. To add a carousel to another project,
   copy the Bomaly markup structure (`.carousel-track` > `.carousel-slide` >
   `img`, one slide per image) — the script finds it automatically, no JS
   changes needed.

---

## Running / deploying it

No build tools needed.

- **Locally**: double-click `index.html`, or run a simple server (e.g.
  `npx serve`) from inside the `portfolio/` folder.
- **Deploying**: drag the whole `portfolio/` folder into Netlify/Vercel's
  drop-zone, or push it to a GitHub repo and enable GitHub Pages — no
  configuration required since it's static files.
