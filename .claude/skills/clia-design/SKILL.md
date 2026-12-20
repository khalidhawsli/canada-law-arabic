---
name: clia-design
description: Design rules for canadalawarabic.ca (Canada Law in Arabic Foundation). Use for any page, component, style or copy change on this site. Takes priority over any other design skill.
---

# CLIA website design rules

These rules come first. Where another design skill disagrees, follow this one. Use `impeccable` (craft-floor, polish, audit) and `ui-ux-pro-max` (UX checklist) for mechanics only: their law-firm suggestions (navy and gold, serif display, credential badges, metric animations) do not apply, because CLIA is not a law firm.

## Who the site is for

- Canada Law in Arabic Foundation (قانون كندا بالعربي): a federal non-profit, Corporation No. 1785540-1, Red Deer, Alberta.
- It gives free Arabic legal and civic education about Canadian and Alberta law to newcomers and families.
- It is not a law firm. No legal advice, no fees, no client intake, no case questions. Nothing on the site may suggest otherwise (no "book a consultation", no intake forms, no "our lawyers").
- The founder is not licensed to practise law in Alberta. Never present him as an Alberta lawyer.

## Language and direction

- Arabic first. Every page is `<html lang="ar" dir="rtl">`. Arabic content comes before English on every page.
- Use logical CSS only: `margin-inline-start`, `padding-inline`, `inset-inline-start`, `border-inline-start`, `text-align: start`. Never `left`/`right` for layout.
- Mirror directional icons in RTL (chevrons, arrows). Use the `.chev` SVG; it flips with `:dir(rtl)`.
- English blocks get `lang="en" dir="ltr"` on their container so they read LTR with the Latin font.
- Arabic and English sit face to face, not one under the other: `.pair` puts Arabic in the right column and English in the left, and stacks them (Arabic first) below 760px. Lists that match line for line (series, curriculum units) are rows: Arabic cell | English cell.
- Every button, menu item and link with a chevron carries both languages: Arabic label first, English label beside it (`btn()`, `.nav-en`, `.go-en`).
- Legal terms appear in Arabic with the English term beside or beneath them, as on our reels: use `<span class="term"><span>عربي</span> <span lang="en" dir="ltr">English term</span></span>` or the `.terms` list.
- Bilingual rule from the reels: Arabic carries the explanation, English carries the legal terms. Do not machine-translate legal content; if Arabic text for a section does not exist yet, keep the English section and flag it.

## Type

- Arabic headings: Noto Naskh Arabic 600/700.
- Arabic body: IBM Plex Sans Arabic 400/500/600.
- Latin: IBM Plex Sans 400/500/600 (same family as the Arabic body).
- Arabic body at least 18px (site uses 19px), line-height 1.8 or more. English body 17px, line-height 1.65.
- Reading width about 40rem for prose. Sentence case. No all-caps labels, no letter-spaced eyebrows.

## Colour

| Token | Hex | Use | Contrast on white |
|---|---|---|---|
| `--ink` | #1D1B33 | body text | 16.7 (AAA) |
| `--ink-2` | #45435E | secondary text | 9.5 (AAA) |
| `--indigo` | #34307E | headings, links, primary button | 11.2 (AAA) |
| `--band` | #F3F2F8 | alternate section background | ink 15.0 |
| `--tint` | #E7E5F5 | term chips, hover | ink 13.5 |
| `--notice` | #FBF4E2 | legal notice box only | ink 15.2 |
| `--accent` | #2F7D6D | prairie teal: thin rules, list markers, the bracket rule; never body text | 5.2 |

- Body text must reach AAA (7:1). UI text at least AA.
- Indigo comes from the logo. The logo's red stays inside the logo; do not use it in the UI.
- The signature device is the bracket rule from the logo (a line with short end ticks), used under page titles. One memorable thing; everything else stays quiet.

## Banned

Gradients, neon colours, blobs, glassmorphism, bouncy or entrance animations, stock gavels or scales of justice, emoji in the UI, pop-ups, modals, cookie walls, dismissable banners, invented testimonials, invented numbers or statistics, partner logos we do not have, stock photos of people.

## Structure

- Nav: الرئيسية · المواضيع · البرامج · عن المؤسسة · تواصل.
- Topic hubs match the reel series: العقارات (Real Estate), الطلاق والأسرة (Divorce and Family), حوادث السيارات (Car Accidents), التثقيف المدني والسياسي (Civic and Political). Other guides (tenancy, employment, police) sit under them on /topics.
- Each hub: Arabic explanation, legal terms list, reels (linked thumbnails to YouTube; no autoplay embeds), the English guide, the notice, help links, one next step.
- Social links everywhere in the footer: TikTok, Instagram, Facebook, YouTube, LinkedIn, all @canadalawarabic.
- Required pages: about, contact, privacy, disclaimer.

## Every page must have

1. Plain-language Arabic.
2. The notice in both languages: «معلومات قانونية عامة وليست استشارة قانونية.» / "General legal information only, not legal advice." (top strip plus the notice box near the end).
3. Exactly one calm next step (`.next`): one link, plain verb, no urgency.

## Build rules

- Plain static HTML and one `style.css`. No framework, no build step, no JS except the existing Google Analytics snippet and click tracking.
- Keep URLs, titles, meta descriptions, canonical tags, Open Graph tags and JSON-LD.
- Visible keyboard focus, skip link, `prefers-reduced-motion` respected, responsive to 360px, checked at 375, 768, 1024 and 1440.
- Touch targets at least 44px (nav, buttons, footer links). Colour transitions 150ms ease-out at most; no other motion.
- No side bars on boxes (one-sided borders). Series and topic lists are rows (Arabic column, English column), not identical card grids.
- Change design, not facts: never edit legal content, dates, numbers or names while restyling.
