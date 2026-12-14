# WAHAB — AI Image Prompts

Every image in `images/` currently holds a branded placeholder with the exact final filename. Generate each image, save it with the **same filename** (JPG), and overwrite the placeholder. No code changes are needed.

## Shared style block
Paste this at the end of **every** prompt so the whole set looks like one campaign:

> Quiet luxury editorial photography, Old Money aesthetic, soft natural window light, muted film-like colour grade, palette of deep forest green, warm ivory, espresso brown and champagne gold, shallow depth of field, 85mm lens, high-end fashion magazine quality, no visible text, no logos, no watermark.

## Logo rule (important)
AI tools draw lettering badly. In every prompt below the branding area is deliberately **blank** (plain chest, plain leather panel). After generating, overlay the real logo:

1. Open the image in Canva, Photopea (free) or Photoshop.
2. Import `images/logo-emboss.svg` (single colour, uses champagne gold).
3. Place it on the blank area, scale it small and centred.
4. Reduce opacity to 85–90% and apply a slight blur (0.3 px) or "Multiply" blend mode on leather so it looks stamped.
5. For embroidery on polos, use `logo-monogram.svg`, small, on the left chest.
6. Export as JPG with the same filename.

## Prompts

| Filename | Size | Prompt |
|---|---|---|
| `hero-campaign.jpg` | 1920×1080 | Wide cinematic campaign photo, a tall gentleman in his 30s in a forest green wool blazer over an ivory linen shirt, standing in a grand wood-panelled heritage library, golden window light from the right, empty space on the left for text. |
| `category-clothing.jpg` | 800×1000 | Portrait of a male model in an ivory linen shirt and espresso trousers, leaning on a stone wall, European courtyard, plain shirt with no print. |
| `category-bags.jpg` | 800×1000 | Close editorial shot of a man's hand holding a structured espresso leather briefcase, tailored sleeve visible, front panel plain and smooth. |
| `category-accessories.jpg` | 800×1000 | Flat lay on dark walnut: brown leather bifold wallet, cardholder, brass pen and watch, soft shadows, plain leather with no text. |
| `featured-collection.jpg` | 1000×1250 | Male model in an espresso brown soft-shouldered blazer, ivory shirt, stone pleated trousers, hands in pockets, warm study interior. |
| `product-linen-shirt-ivory.jpg` | 800×1000 | Ghost-mannequin product photo of an ivory linen shirt, plain chest with a clean blank area at the left breast, warm neutral studio background. |
| `product-polo-forest.jpg` | 800×1000 | Product photo of a forest green knit polo shirt, plain left chest with a small blank area for a crest, neutral studio backdrop. |
| `product-blazer-espresso.jpg` | 800×1000 | Product photo of an espresso brown unstructured wool blazer on a mannequin, horn buttons, neutral studio backdrop. |
| `product-trousers-stone.jpg` | 800×1000 | Product photo of stone-coloured pleated tailored trousers, folded over a wooden hanger, soft studio light. |
| `product-briefcase.jpg` | 800×1000 | Product photo of an espresso full-grain leather briefcase with brass hardware on a pale stone surface, **plain unmarked front panel** for the emboss overlay. |
| `product-duffle.jpg` | 800×1000 | Product photo of a leather weekender duffle bag in tan and espresso, brass zip, plain side panel, resting on a vintage travel trunk. |
| `product-wallet.jpg` | 800×1000 | Macro product photo of a dark brown leather bifold wallet, visible stitching, smooth blank area at the lower corner for a foil stamp. |
| `product-cardholder.jpg` | 800×1000 | Product photo of a slim leather cardholder with two cards peeking out, plain surface, warm shadows. |
| `philosophy-craft.jpg` | 1000×1200 | Close-up of a craftsman's hands hand-stitching brown leather on a workbench, tools softly out of focus, golden light. |
| `gallery-1.jpg` | 900×1200 | Model in an ivory linen shirt on a sunlit stone terrace with olive trees, relaxed pose, plain shirt. |
| `gallery-2.jpg` | 900×900 | Espresso leather briefcase on a walnut desk beside a lamp and books, plain front panel. |
| `gallery-3.jpg` | 900×900 | Leather duffle bag beside a vintage trunk at the foot of a wooden staircase, plain side panel. |
| `gallery-4.jpg` | 900×1200 | Model in a forest green polo shirt leaning on a vintage car, plain left chest, soft overcast light. |
| `gallery-5.jpg` | 1400×900 | Wide shot of a gentleman in a charcoal blazer reading in a library, shelves and warm lamps. |
| `about-story.jpg` | 1000×1250 | A tailor's atelier: fabric swatches, chalk, scissors, a mannequin in an unfinished blazer, warm light. |
| `about-craft.jpg` | 1000×800 | Hands stitching the handle of a leather briefcase, brass tools, shallow depth of field. |
| `about-lifestyle-1.jpg` | 900×1200 | Man in a forest green blazer walking through an arched stone courtyard, motion-soft background. |
| `about-lifestyle-2.jpg` | 900×1200 | Model in an ivory linen shirt on a terrace at golden hour, plain shirt. |
| `about-lifestyle-3.jpg` | 1400×900 | A gentleman reading by a tall window, espresso leather briefcase on the floor beside him, plain front panel. |
| `contact-boutique.jpg` | 1000×1100 | Interior of a quiet luxury menswear boutique: dark green walls, brass rails, walnut shelves, folded linen, leather bags on a table. |

## Logo files (already created as SVG)

| File | Use |
|---|---|
| `logo-full.svg` | Shield, monogram, wordmark and tagline (footer, print). |
| `logo-monogram.svg` | Compact W shield (favicon, embroidery, wallets). |
| `logo-nav.svg` | Horizontal logo for the navigation bar. |
| `logo-emboss.svg` | Single-colour mark for leather embossing, foil stamps and clothing labels. |
