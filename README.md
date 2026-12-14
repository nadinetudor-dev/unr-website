# UNbreakable România homepage

A static build of the "Homepage v12" artboard from the UNbreakable România design canvas.

- `index.html`: the page markup, carried over from the design as-is (inline SVG illustrations, Romanian copy).
- `css/styles.css`: the design's stylesheet, with design tokens as CSS custom properties on `.v7`, plus a small phone-width menu block at the end.
- `js/menu.js`: opens the main menu at phone width, and stops the newsletter form from submitting until it has a backend.

Fonts (Unbounded, Poppins) load from Google Fonts. Links are `href="#"` placeholders, as in the design.

To preview, open `index.html` in a browser, or serve the folder:

    python3 -m http.server 8000
