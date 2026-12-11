# Studio Membership — V1

Preview site for a members-only studio subscription platform (adults 18+, audience 29–100).

> **Status:** preview / scaffold. This repository currently hosts the static marketing preview. The production platform (auth, age assurance, CCBill billing, Bunny Stream delivery) is specified in the V1 build plan and moves to dedicated hosting before billing goes live — GitHub Pages is used strictly for preview.

## Structure

```
index.html     Preview landing page (static, no dependencies)
styles.css     Accessibility-first styles: 20px base, high contrast, 48px targets
404.html       Not-found page
```

## Local preview

```sh
python -m http.server 8080
# open http://localhost:8080
```

No build step, no framework, no external assets — the page renders offline and loads in well under a second.

## Accessibility commitments (WCAG 2.2 AA target)

- 20px base type, 1.6 line height, support for 200% zoom without loss of content
- Keyboard-first: skip link, visible focus outlines, native `<details>` FAQ
- High contrast palette (ink `#171614` on paper `#fbf8f2`), `prefers-contrast` support
- `prefers-reduced-motion` respected — no autoplay, no animation dependence
- Semantic landmarks (`header`/`nav`/`main`/`footer`), labelled sections
- Plain-language copy, 56px primary buttons, no dark patterns

## Hosting

- **Preview:** GitHub Pages — `https://ibalofa.github.io/studio-membership-platform/`
- **Production (at launch):** custom domain on adult-permitted hosting; app on an adult-friendly VPS with Cloudflare edge, video on Bunny Stream, billing via CCBill. See the V1 build plan.

## Privacy note

The client-facing V1 build plan and SOW are **not** published in this repository; they are held privately and regenerated from their own HTML source.

## Next steps

1. Domain purchase and DNS (Cloudflare) → point the Pages preview, then production A/CNAME records at launch.
2. Approve visual direction → replace preview copy and plans with final content.
3. Biller, age-assurance and video accounts under the client entity.
