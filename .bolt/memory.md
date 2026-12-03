# Project memory

## Product intent & audience

- Redesign of Minchi website into a modern, minimal, premium brand experience.
- Showcases two main offerings: **Minchi Operate** and **Minchi Business**; also Apps page and Contact page.
- Audience: businesses evaluating Minchi products; site must feel production-grade.
- Site is deployed/hosted on Railway (railway.app).
- **Minchi Finance** is now positioned as the core Minchi module: consolidates financial data from all connected modules automatically, no accounting knowledge needed. Philosophy: "Understand your business finances — no accountant needed." Platform targets: Web, Android, iOS.

## Brand personality & voice

- Minimal, premium, refined; avoid cookie-cutter or generic templates.
- Official Minchi icon (`Minchi_Logo.png`) is canonical for all brand-mark contexts.
- Finance marketing copy favors plain-language value story (no double entry, everything collects into Finance) over accounting jargon/feature lists.

## Visual design & UX direction

- Framework: Vite + React (JSX), Tailwind CSS, Lucide React icons, `@/` path alias → `src/`.
- Homepage "How would you like to manage your business?" tiles: Minchi Pro tile navy background, Minchi AI tile white — each tile color-matches its logo's background, logos filling the tile.
- Apps hero: description sentence removed; device graphic sits beside text only.
- Business "What we do" steps (01–04): animated gradient highlight ring travels circle-to-circle in a continuous loop with wave motion.
- Ecosystem section: single vertical card, top-to-bottom story — Operate → Minchi hub → Business — with labeled connection lines and moving dots. No chips, side-by-side cards, caption pills, or glow rings. Ecosystem story and checklist now include Minchi Finance as the core.
- Apps page: featured Finance section directly below hero — "Core module" badge with live pulse, "Under development" badge, philosophy line, and preview of money snapshot (Money Earned, Money Spent, Money Left, Customers Owe You, You Owe Others, Cash & Banks) with platform dev-status markers. Modules intro states every module feeds Finance.
- Navigation: desktop "Log in" + "Let's Talk" CTA; mobile menu stacks "Log in" above "Let's Talk". Footer "Product access" column ("Log in", "Sign up"). Login/signup → external portal (`business.minchihq.com/login`, `/signup`).

## Decisions, constraints & rationale

- Do not install extra UI/icon/theme packages beyond template defaults unless explicitly requested.
- Contact form emails submissions to **minchihq@gmail.com** (tabular fields) via a free email-delivery service; one-time inbox confirmation required. Chosen to avoid backend setup on Railway.
- Finance is presented simply on the marketing site (value story, not full feature list); a dedicated Finance detail page was offered as possible next step, not yet built.
- Validation pattern: typecheck + production build before considering work complete.

## Open questions & assumptions

- Assumed `Minchi_Logo.png` is the only approved brand icon.
- Color/typography system not explicitly defined — inferred (navy/white noted for logo tiles).
- Responsive breakpoints and accessibility requirements not yet specified.
- Contact email delivery depends on one-time confirmation having been completed; delivery failures unverified.
- Detailed Finance requirements doc exists (reports, AI integration, permissions, phases) but no dedicated Finance page yet — awaiting user decision.