# Project memory

## Product intent & audience

- Redesign of Minchi website into a modern, minimal, premium brand experience.
- Showcases two main offerings: **Minchi Operate** and **Minchi Business**; also Apps page and Contact page.
- Audience: businesses evaluating Minchi products; site must feel production-grade.
- Site is deployed/hosted on Railway (railway.app).

## Brand personality & voice

- Minimal, premium, refined; avoid cookie-cutter or generic templates.
- Official Minchi icon (`Minchi_Logo.png`) is canonical for all brand-mark contexts.

## Visual design & UX direction

- Framework: Vite + React (JSX), Tailwind CSS, Lucide React icons, `@/` path alias → `src/`.
- Homepage "How would you like to manage your business?" tiles: Minchi Pro tile uses navy background, Minchi AI tile uses white background — each tile color-matches its logo's own background, with logos filling the tile.
- Apps hero: description sentence removed; device graphic sits beside text only.
- Business "What we do" steps (01–04): animated gradient highlight ring travels from circle 01 through 02, 03, 04 in a continuous loop, paired with a wave motion.
- Ecosystem section: single vertical card telling a top-to-bottom story — Operate ("We manage your information") → Minchi hub ("One platform") → Business ("You manage your operations"), with two labeled connection lines and a gently moving dot on each. No chips, side-by-side cards, caption pills, or glow rings.
- Navigation: desktop has "Log in" link + "Let's Talk" CTA; mobile menu stacks "Log in" above "Let's Talk". Footer has a "Product access" column ("Log in", "Sign up").
- Login/signup point to external portal (`business.minchihq.com/login`, `/signup`).

## Decisions, constraints & rationale

- Do not install extra UI/icon/theme packages beyond template defaults unless explicitly requested.
- Contact form emails submissions to **minchihq@gmail.com** (name, business, email, WhatsApp, interest, message as a table) via a free email-delivery service; first-time use requires a one-time confirmation click in that inbox. Chosen to avoid backend setup on Railway.
- Ecosystem motion kept minimal (dots along lines) over complex multi-element animations.
- Validation pattern: run typecheck + production build before considering work complete.

## Open questions & assumptions

- Assumed `Minchi_Logo.png` is the only approved brand icon; no alternate lockups provided yet.
- Color/typography system not explicitly defined — inferred from existing implementation (navy/white noted for logo tiles).
- Responsive breakpoints and accessibility requirements not yet specified.
- Contact email delivery depends on the one-time confirmation having been completed; delivery failures unverified.