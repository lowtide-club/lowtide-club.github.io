# Lowtide-club site — design system

Screen: studio homepage. Visitors: people who use our apps, and people who may hire us.
First thing seen: name + what we do + "Start a project". Feel: calm, crafted, trustworthy (low tide: quiet, warm, unhurried).

## Colour (semantic tokens, 60/30/10)
| Token | Light | Dark | Role |
|---|---|---|---|
| bg | #F7F3EE | #0F0D0C | page 60% |
| surface | #FFFFFF | #181514 | cards |
| ink | #1B1714 | #F1EBE5 | text (≥ 12:1) |
| mute | #6B615A | #A69C94 | secondary text (≥ 4.5:1 on bg and surface) |
| line | #E6DED5 | #2A2421 | 1px borders |
| accent | #B3561A | #F0A868 | 10%: primary button, links, active (≥ 4.5:1) |
| on-accent | #FFFFFF | #1B1714 | text on accent |
Shadows are tinted with ink at 6–10%, never pure black.

## Type
System UI stack (no web-font request). 4 sizes: 15 / 17 / 22 / 48 (hero, clamp to 36 on phones). 2 weights: 400 / 650. Body line-height 1.6.

## Space, shape
8pt: 8, 12, 16, 24, 32, 48, 64, 96. Radius 12 (controls), 20 (cards). Section gap 96 desktop / 64 phone.

## Icons
One inline SVG set, 24px grid, 1.75 stroke, round caps. No emoji.

## Components
- Button primary (accent fill), secondary (surface + line). Min height 44.
- App card: icon 72, name, one-line promise, 3 highlights, platform chip, whole card is the link.
- Service card: icon in tinted square, title, two sentences.
