# Hello Subconscious — Performer Optimization handoff

## Objective
Review the accompanying standalone HTML mockup locally on the Mac Studio. Do not deploy or modify production until Damian approves. Proposed route: `/performer-optimization`.

## Source and design
Repository: https://github.com/DamiMiller/hellosubconscious-website
Reference `src/app/globals.css`, `src/app/layout.tsx`, `src/app/page.tsx`, `src/app/program/page.tsx`. Next.js 16.2.1, React 19, Tailwind 4. Read AGENTS.md and the relevant local Next.js documentation before implementation. Use existing shared navbar/footer and Next font variables. Palette: background #0f172a, foreground #f1f5f9, accent #c9a96e, muted #94a3b8, card #1e293b, border #334155, footer #0b1120. Playfair Display headings; DM Sans body. Match centered hero, gold eyebrow, pill CTA, subtle gradient dividers and rounded slate cards. The standalone mockup uses Google Fonts over the network with fallbacks; the native site should use its existing font setup.

## Service scope
Performer Optimization is the umbrella; Vocal Optimization is a branch. Separate vocal dials: range, volume, power, expression, consistency and regained access. Other applications: stage fright, freezing under pressure, instrumental performance, acting and artistic expression. Audiences: opera singers, other vocalists, musicians, actors and professional talent. Focus on potential access to existing or underutilized capabilities, not skill instruction. Keep proprietary method private. No guaranteed outcomes or invented testimonials; distinguish coaching from medical voice care.

## Implementation after approval
Inspect the local checkout and current branch; preserve existing changes. Create a feature branch and implement a native route with metadata and existing shared layout. Consider a navigation entry only after approval. Existing introductory booking URL is https://calendly.com/damian-hellosubconscious/intro-session-30-min (verify before publishing). Run lint/build and review mobile and desktop locally. Confirm actual Cloudflare/Wrangler deployment configuration on the Studio; it was not verified in this chat. Do not publish without approval.

## Status
HTML is an unpublished concept based on repository source, not a verified screenshot of production. No repository changes or email delivery were made. Visual browser testing remains to be done.