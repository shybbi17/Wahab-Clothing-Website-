# WAHAB Luxury Fashion Website

HTML5 + CSS3 only. No JavaScript, no frameworks. A fictional brand created for a university project.

## Folder structure

```
wahab-website/
├── index.html
├── about.html
├── contact.html
├── style.css
├── IMAGE-PROMPTS.md
├── README.md
└── images/
    ├── logo-full.svg  logo-monogram.svg  logo-nav.svg  logo-emboss.svg
    └── hero-campaign.jpg, category-*.jpg, product-*.jpg, gallery-*.jpg,
        about-*.jpg, philosophy-craft.jpg, featured-collection.jpg, contact-boutique.jpg
```

## How to open it

1. Unzip the folder (keep `images/` next to the HTML files).
2. Double-click `index.html`. It opens in your browser. No server is needed.
3. Use the menu to visit About and Contact.

## Replacing the placeholder images

The `images/` folder holds branded placeholders. Generate real images using `IMAGE-PROMPTS.md`, save each with the **same filename**, and overwrite the placeholder.

## How the code works (beginner guide)

**HTML** is the structure. Each page has a `<header>` (menu), a `<main>` (content in `<section>` blocks) and a `<footer>`. Each product is an `<article class="product-card">` holding an image, name, price and a button.

**CSS** (`style.css`) is the design, organised in numbered sections:
- **Variables** (`:root`) store the five brand colours once, so they can be reused as `var(--gold)`.
- **CSS Grid** builds the category cards, product grid, gallery and page layouts.
- **Flexbox** aligns the navigation, footer bottom row and newsletter form.
- **Transitions and hover effects** zoom images (`transform: scale`), animate menu underlines and lift buttons.
- **Responsive typography** uses `clamp()` so text scales smoothly between phone and desktop.
- **Media queries** change the layout at 1199px (laptop), 991px (tablet) and 640px (mobile).
- **Mobile menu** uses a hidden checkbox plus the `:checked` selector, which works with zero JavaScript.
- On phones, categories become a swipeable row using `scroll-snap`.

## Honest notes

- Shopping buttons, the newsletter and the contact form are **display-only**. They do not buy, send or store anything, and the pages say so.
- Prices, address, phone, email and social handles are fictional.
- Fonts are system fonts (Georgia and Helvetica/Arial) so the site works offline.

## Presenting to your teacher

1. Start with the brand concept and colour palette, showing the exact hex values.
2. Show the logo system: full, monogram, nav and emboss versions.
3. Walk through the homepage top to bottom, naming each required section.
4. Resize the browser live to demonstrate desktop, tablet and mobile layouts, including the CSS-only menu.
5. Open `style.css` and point to Grid, Flexbox, variables, transitions and media queries.
6. Explain the AI-image workflow: prompts, blank branding areas and logo overlay.
7. Be upfront that it is HTML/CSS only and the forms and buttons are demonstrations.
