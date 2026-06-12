# Odoo Design Exercise

Landing page design built as part of the Odoo design challenge, using Bootstrap 5.3 and SCSS.

## Structure

```
├── index.html
├── assets/          # Images, logos, icons
├── fonts/           # Nunito Sans (woff2)
├── css/             # Compiled CSS (do not edit manually)
└── scss/
    ├── main.scss        # Entry point — imports all partials
    ├── bootstrap.scss   # Bootstrap config + theme-colors + imports
    ├── _variables.scss  # Color variables + @font-face
    ├── _mixins.scss     # Reusable mixins (hover-scale, clip-path-diagonal, icon-hover)
    ├── _base.scss       # :root CSS variables, .card, .text-muted, .bg-secondary-light
    ├── _navbar.scss     # Navbar, hamburger animation, .btn-sign-in
    ├── _buttons.scss    # btn-primary, btn-light, btn-arrow, btn-learn-more
    ├── _hero.scss       # Hero section, .hero-card, .credit-card
    ├── _info-path.scss  # Tools / Features / Technology / Install + utilities
    ├── _awards.scss     # Awards section
    ├── _faq.scss        # Accordion / FAQ
    └── _footer.scss     # Footer
```

## Compiling SCSS

Bootstrap is included as an npm package. Compile with Sass:

```bash
# One-time build
npx sass scss/bootstrap.scss scss/bootstrap.css
npx sass scss/main.scss scss/main.css

# Watch mode (recompiles on every change)
npx sass --watch scss/main.scss scss/main.css
```

> Never edit `scss/bootstrap.css` or `scss/main.css` directly — they will be overwritten on the next compile.

## Making changes

| What to change                       | File                      |
| ------------------------------------ | ------------------------- |
| Colors / fonts                       | `scss/_variables.scss`    |
| Bootstrap breakpoints / theme-colors | `scss/bootstrap.scss`     |
| Reusable patterns                    | `scss/_mixins.scss`       |
| Section-specific styles              | the corresponding partial |

## Bootstrap customization

`bootstrap.scss` overrides several Bootstrap defaults before the import:

- `$primary` → `#038aff`
- Custom breakpoints and container widths
- Extra theme-colors: `odoo-green`, `odoo-gray`, `odoo-dark`
- Extra spacers: `2-5` (0.75rem) and `6` (4rem)

## Installing dependencies

```bash
npm install
```

---

## Design decisions & reflection

The brief stated the result doesn't need to be pixel-perfect. I chose to make it as close as possible anyway, because it came with a few genuinely interesting technical challenges.

**One deliberate deviation from the design:** I added a visible border to the sign-in button. Without it the button is easy to miss. On mobile the anchor tag stretches to full width, and the border makes that stretch visible bringing it in line with the Buy now button.

**Award cards:** I would either center these on the page (consistent with all other content), or turn them into a full-width marquee. That said, the way the cards are currently positioned was itself an interesting Bootstrap problem to solve.

**Colors:** The palette works well overall. In hindsight, the blue could have been a shade darker, and the purple could have leaned slightly darker and more blue, both would add a bit more depth.

**Manage Cards card:** Keeping this interactive makes the feature section feel less like a screenshot and more like a product preview. There are a lot of directions to take it further, hoverable buttons and cards, animated card numbers, and so on.

**Diagonal clip-paths:** Applied to the hero, awards section, and footer. Breaking up the rectangular stacking makes the page feel more dynamic and less static.

**Removed the `xxl` breakpoint:** At `xxl` the layout felt too stretched. The `xl` container width is the sweet spot, the whitespace on the sides gives the content room to breathe.
