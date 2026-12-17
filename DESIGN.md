# KeepGitnIt.Com — Design Reference

A snapshot of the site's visual design as of Dec 2026. Source of truth is the code; this file records the intent so the look can be rebuilt or extended consistently.

## Brand

- **Name:** KeepGitnIt.Com — "AI Consultant · Let's Find Your Use Case"
- **Audience:** local service businesses (HVAC, plumbing, landscaping, cleaning, pest control, electrical, roofing, pool service)
- **Tone:** direct, plain-spoken, ROI-focused. Dark and confident, with gold as the single accent.
- **Logo:** `public/logo.png` (square crop, shown 96px in the navbar and 80px in the footer, `object-cover`)

## Color

| Token | Hex | Use |
|---|---|---|
| Gold | `#F5B420` | accent: eyebrow labels, highlights, primary buttons, link hover |
| Gold dark | `#D99B10` | button hover |
| Black | `#0a0a0a` | hero, dark sections, footer, headings on light |
| Charcoal | `#111111` | mobile menu on dark pages |
| White | `#ffffff` | light sections, page background |
| Slate 50 / 100 | Tailwind `slate-50`, `slate-100` | card fill and border on light sections |
| Slate 400–500 | Tailwind `slate-400`, `slate-500` | body text (on dark / on light) |

Dark surfaces use translucent white (`bg-white/5`, `border-white/10`, hover `bg-white/10`) rather than solid greys. Defined in `src/app/globals.css` (`--gold`, `--gold-dark`, `--black`, `--charcoal`).

## Typography

- **Headings:** Playfair Display (`font-serif`), weight 900 (`font-black`). Hero `text-5xl` / `lg:text-7xl`, leading `1.05`. Section titles `text-3xl` / `lg:text-4xl`.
- **Body / UI:** Geist Sans. Body copy `text-sm`–`text-lg`, `leading-relaxed`.
- **Eyebrow labels:** `text-sm font-bold uppercase tracking-widest` in gold (e.g. "Sound Familiar?", "What We Do").
- **Hero badge:** gold on `bg-[#F5B420]/10`, `text-xs font-bold uppercase tracking-widest`, pill shape.
- **Wordmark:** `text-xl font-black tracking-tight`.

## Layout

- Content width `max-w-7xl mx-auto`, horizontal padding `px-6`.
- Sections alternate **dark (`#0a0a0a`) → light (white) → dark** with `py-20` vertical rhythm.
- Grids: 1 column on mobile, 2 at `sm`, 3 at `lg`, with `gap-6`.
- Hero: two columns on large screens — headline and CTAs on the left, a portrait 9:16 YouTube card (320–360px wide) on the right that overflows below the fold. Hidden below `lg`.
- Footer: black, 3 columns (brand + email, Services links, Get Started links), copyright strip below a `border-white/10` rule.

## Components

- **Navbar** (`src/components/Navbar.tsx`): `variant="dark"` (transparent, white text, over the hero) or `"light"` (white with bottom border). Links: Services, ROI Calculator, Contact, plus a gold **Book a Call** pill. Hamburger menu below `md`.
- **Primary button:** gold pill, black bold text, `rounded-full`, hover to gold dark. Sizes `px-5 py-2.5` (nav) and `px-7 py-3.5` (hero).
- **Secondary button:** transparent pill, `border-white/20`, white text, `hover:bg-white/5`.
- **Cards (light):** `bg-slate-50 border border-slate-100 rounded-2xl p-6`, emoji icon (`text-3xl`), bold title, slate-500 description.
- **Cards (dark):** `bg-white/5 border border-white/10 rounded-2xl p-8`, title turns gold on hover, "Learn more →" in gold.
- **Form fields (contact):** `border-slate-300 rounded-lg px-3 py-2.5 text-sm`, gold focus ring.
- **Icons:** emoji, not an icon library.

## Pages

| Route | Purpose |
|---|---|
| `/` | Hero + video, pain points, three pillars, stats, industries |
| `/services` | Service detail, comparison table, `#marketing` anchor |
| `/roi-calculator` | Interactive savings calculator (`RoiCalculator.tsx`) |
| `/contact` | Lead form, posts to `/api/contact` (Resend) |

## Open items

- The hero video still uses a placeholder (`YOUTUBE_VIDEO_ID = "REPLACE_WITH_YOUR_VIDEO_ID"` in `src/app/page.tsx`).
- The footer email shows `mike@mikewenger.us`; `mike@keepgitnit.com` now forwards to the same inbox if you want the branded address.
