## 1. `*` reset in menu.css

- Beats: every class that sets a margin or a padding (`px-*`, `py-*`, `mt-*`).
- Why: CSS outside a layer beats the Tailwind utilities layer, whatever the specificity.

## 2. `a` rule in menu.css

- Beats: `text-white` on the buttons, and the pale color the header links inherit.
- Why: same reason, the rule is outside any layer.

## 3. `h2` rule in menu.css

- Beats: `text-3xl` and `text-white` on the features heading.
- Why: same reason.
