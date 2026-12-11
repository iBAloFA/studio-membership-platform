# Studio — community app & private studio (V1 preview)

Marketing preview for a bear-community app (iOS + Android + web) with a private studio library. Adults 18+.

> **Status:** preview. This repository hosts the static landing page only. The product itself — Expo/React Native app, Next.js web, shared API, billing (CCBill web + RevenueCat IAP), age assurance, chat and moderation — is specified in the program documents (V1 Build Plan & SOW + App Addendum) and moves to dedicated hosting before billing goes live.

## Product shape (phased, one core)

| Phase | Product | Notes |
|---|---|---|
| A | Studio membership web | Streaming catalogue, CCBill, age assurance, accessibility-first |
| B | Companion app (members) | Nearby grid, profiles, chat, private albums, studio playback — Expo (iOS/Android/PWA) |
| C | Standalone mode / second brand | Free + PRO social product on the same multi-tenant core |

## Structure

```
index.html     Preview landing (app-first, original identity — not a Growlr clone)
styles.css     Accessibility-first dark theme: 20px base, high contrast, 56px targets
404.html       Not-found page
```

## Local preview

```sh
python -m http.server 8080
# open http://localhost:8080
```

## Accessibility commitments (WCAG 2.2 AA target)

- 20px base type, 1.6 line height, 200% zoom tolerated
- Keyboard-first, visible focus, native `<details>` FAQ
- High-contrast dark palette, `prefers-contrast` support, `prefers-reduced-motion` respected
- Semantic landmarks and labelled sections; phone mock-up is decorative (`aria-hidden`) with a text alternative
- Plain-language copy, 56px controls, no dark patterns

## Hosting

- **Preview:** GitHub Pages — https://ibalofa.github.io/studio-membership-platform/
- **Production (at launch):** custom domain on adult-permitted hosting; Expo builds for the stores; Next.js web; Bunny Stream; CCBill + RevenueCat.

## Privacy note

Client-facing program documents (V1 Build Plan & SOW, App Addendum) are **not** published in this repository; they are held privately and regenerated from their own HTML sources.

## Next steps

1. Domain purchase + DNS (Cloudflare) → point the Pages preview now, production records at launch.
2. Approve visual direction → final copy and plan pricing.
3. Open store developer accounts (Apple + Google) under the client entity; biller, age-assurance, RevenueCat and video accounts.
