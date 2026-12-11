Stack: HTML + Tailwind v4 Play CDN, already loaded in <head>. Do not add any script or config.
Scope: edit only the selected <section id="features"> in index.html.

Fill the section with a features block for the Mos Eisley Cantina landing page:

- A centered heading block: a small uppercase eyebrow, the <h2 id="features-title">, and one short paragraph.
- Layout: grid grid-cols-1 md:grid-cols-3 gap-6.
- Colors: default Tailwind palette only (violet, amber, fuchsia, slate). The page defines no custom color.
- Each card: an <article> with an icon box (size-12 rounded-xl), an <h3> and one paragraph.
- Card look: rounded-2xl, bg-white/[0.03], border border-white/10, backdrop-blur.
- Hover: a small lift with hover:-translate-y-1 and a brighter border, with a transition.
- Decorative icons get aria-hidden="true".

Copy (exact):

- Live music nightly. Sunset to sunrise, loud enough to drown out a bounty hunter.
- Smugglers welcome. No questions asked. Back booths, no records kept.
- Droids: see house policy. Limits on the floor. Power-down recommended.
