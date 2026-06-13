# 2026 Playing with AI

Using Stitch to design, and Antigravity to refine.

Built with:

- DESIGN.md
- [Stitch](https://stitch.withgoogle.com/)
- [Antigravity](https://antigravity.google/)

[Online demo](https://trudymessingham.co.uk/playground/archer-oak/index.html)

## Implementation Plan: Archer & Oak Website (Vanilla CSS)

Build a premium, high-fidelity responsive website for Archer & Oak based on the DESIGN.md in the project folder. To achieve a stunning first impression, we will use custom Vanilla CSS for flexible styling and a clean structure.

### Proposed Architecture

- `index.html`: The main Landing Page showcasing the Hero, Philosophy Intro, Bento-style Seasonal Collections, The Archive, and the Inquire/Newsletter section.
- `philosophy.html`: The dedicated Philosophy Page diving deep into "Craft & Silence," "The Alchemy of Origin" (material elements), and the brand manifesto.
- `style.css`: A master stylesheet defining the "Ethereal Verdant Minimalism" design tokens using CSS variables, custom typography paired from Google Fonts (`Newsreader` and `Hanken Grotesk`), smooth transition animations, responsive grids, and full support for both Light and Dark modes.
- Interactive Navigation & Theme Toggle: A shared navbar across both pages with a premium dark/light mode toggle.

## Summary of the files created:

- `style.css`: A premium master stylesheet housing the "Ethereal Verdant Minimalism" design system with fluid layout properties, Google Fonts imports (Newsreader and Hanken Grotesk), organic forest palettes, zero-shadow borders, and theme transition timings.
- `index.html`: The home page, incorporating a backdrop-blur responsive navigation bar, a high-contrast hero segment, a seasonal bento-style product grid, archive narrative cards, and a premium "inner circle" email inquiry form.
- `philosophy.html`: The dedicated Philosophy page, featuring the custom craft manifesto narrative, the three element cards (Raw Earth, European Oak, Hand-Forged Metal) with transition zooms, and a prominent editorial quote banner.

### Features Included

- Dynamic Theme Toggle Switch: Integrated directly into the navbar on both pages. It automatically detects and adheres to system preferences (`prefers-color-scheme`), allows manual overrides, and retains user choices across pages using `localStorage`.
- Smooth Intersection Observer Reveals: Built-in animations that dynamically fade and translate sections into view as the user scrolls down the page.

## Notes:

🧪 Please test fully before deploying.

🔧 Code is offered "as is".
