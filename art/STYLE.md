# Game-Tarot art style: riso print shop

Status: approved on 2026-12-24. The reference is `art/images/arcana_16_la_tour.png` (the leaning tower).

## Look

- Looks like a linocut poster printed on a risograph with four inks on cream paper.
- Bold, simple shapes with carved, slightly uneven edges.
- Visible paper grain, halftone dots for shading, and inks printed slightly out of line.
- Flat colour only. No gradients, no glow, no 3D, no thin sketch lines.
- Tone: deadpan humour. The scene is serious, and one small detail is absurd.

## Inks

| Ink | Colour | Use |
|---|---|---|
| Paper | `#F6EBD6` | Background, highlights |
| Midnight indigo | `#232A5C` | Outlines, night, shadows |
| Vermilion | `#E4512F` | Drama, focus |
| Marigold | `#F2B33D` | Light, stars, luck |
| Soft teal | `#4FA39A` | Calm, small areas only |

Use only these inks and their overprints. No other colours.

## Formats

| Type | Size | Framing |
|---|---|---|
| Tarot card | 1024x1536 | Full scene to the edges, main subject in the middle 80%. No frame, number or title: the app adds them |
| Client portrait | 1024x1536 | Waist up, seated and facing the fortune teller, plain one-ink background |
| Background | 1024x1536 | Calm centre so text stays readable |
| Object | 1024x1024 | Single object, centred, paper background |

If a size is not available, use the closest one with the same orientation and write the real size in the done file.

## References

| File | Use |
|---|---|
| `art/images/arcana_16_la_tour.png` | Attach it to every request. It sets the inks, grain, line weight, halftone and way of drawing people |

Take the style from the reference, never its content.

Fix these weaknesses of the reference in new images:

- Dark clothes on the night sky need a clear cream outline, so people stay readable at small size.
- No stray objects that the request does not mention.
- The scene goes right to the edges, with no paper border around it.

## Tarot cards

The deck is the 22 major arcana with Rider-Waite-Smith numbering. Each card keeps the traditional symbols listed in its request, so that a tarot reader recognises it. The drawing itself must be original. Do not copy an existing deck or imitate a living artist.

## Always avoid

Add this to every prompt:

```
text, letters, numbers, title, border, frame, watermark, signature, logo, gradient, glow, photorealism, 3D render, anime, gore, sexualized, extra fingers, copy of an existing tarot deck
```
