# Design system

This is the look that makes the deck read clean and film well off a laptop or phone screen. It is tuned — paste the prompt below **verbatim** into `set_design_prompt` right after `create_deck`. It is injected ahead of every slide, so individual slide prompts can stay short.

## The `set_design_prompt` text (paste verbatim)

> Design system: clean modern FLAT-ILLUSTRATION explainer slides for a short-form video. Pure solid white background (#FFFFFF) on EVERY slide for maximum visibility and contrast, with lots of breathing room. Strictly minimal: ONE single idea per slide, never cluttered. The focal point is one bold, simple, friendly flat vector illustration drawn in a clean modern style with confident thick uniform charcoal outlines and flat solid color fills, using a small cheerful palette of one or two saturated accents (cobalt blue #2D6BFF, coral red #FF5A4D, sunny yellow #FFC53D) plus charcoal near-black (#1A1A1A) line work on white. No gradients, no glossy effects, no textures, no drop shadows (an optional simple flat ground line is fine). Headlines are a big bold rounded geometric sans-serif in charcoal near-black, a short punchy 3 to 5 word phrase in all caps, high contrast and very legible. In 16:9 widescreen use a balanced horizontal composition: headline text on one side and the illustration on the other, OR a centered headline with the illustration beneath, always with abundant white negative space. Playful but crisp and premium, like a polished explainer animation still. NO rock textures, NO cave art, NO busy backgrounds, NO photographs, NO clip-art, NO watermark.

Note: the "caveman" is in the *narration*, not the visuals. Do **not** make the slides look like cave paintings — that was an early misread. The slides are clean and modern; the comedy comes from the voiceover and the dumb-genius illustrations.

## Palette

| Role | Hex |
|---|---|
| Background | `#FFFFFF` (pure white, every slide) |
| Line work / headline | `#1A1A1A` (charcoal near-black) |
| Accent 1 | `#2D6BFF` (cobalt blue) — primary object color |
| Accent 2 | `#FF5A4D` (coral red) — highlights, error/X marks |
| Accent 3 | `#FFC53D` (sunny yellow) — stars, points, emphasis |
| Success | a clean green check (`#2BBF4E`-ish) when you need "done/correct" |

Use **one or two** accents per slide. Charcoal + one accent is the safest, punchiest combo.

## Type

- Big **bold rounded geometric sans-serif**, ALL CAPS, charcoal.
- 3–5 words max. Must be legible at thumbnail size and when re-filmed off a screen.
- For "name the concept" and "punchline" slides, make the headline **centered and largest**, optionally putting the key term in cobalt.

## Layout

- **16:9:** text on one side, illustration on the other (horizontal balance). Or centered headline + illustration beneath for title beats.
- **1:1:** stacked — headline top, illustration centered below.
- Always leave **abundant white space**. Crowding kills legibility on a phone feed.

## Material rules (what makes it look "designed" not "AI clip-art")

- Flat fills only. **No gradients, no glossy highlights, no 3D, no drop shadows** (a single flat ground line is OK).
- Thick, uniform charcoal outlines on every shape.
- No photographs, no stock, no clip-art, no watermarks, no textured backgrounds.
- Every slide prompt should end with the exclusion list so the renderer stays disciplined.

## Character consistency

If the deck has a recurring mascot/object (a robot, a vacuum, a coin), **describe it identically every time**: same body color, same face placement, same shape. The most common defect is the same character drawn differently across slides. Fix by rewriting the off-model slide with the locked description (e.g., "a low white disc with a dark charcoal front bumper, a small cobalt lidar puck on top, and two cute eyes on the FRONT rim").
