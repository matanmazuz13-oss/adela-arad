# Handwritten title ("בוטיק אדלה")

The hero title is an SVG: the Frank Ruhl Libre letters (weight 500), revealed through a mask whose pen lines
are drawn one by one in writing order, right to left (js/main.js, "hero intro"). These scripts make that SVG.

Run from this folder (needs: pip install fonttools brotli uharfbuzz scikit-image numpy pillow; Playwright):

    python3 shape.py        # letter outlines + positions from ../fonts/frank-ruhl-hebrew.woff2 -> glyphs.json
    node render.js 0.5      # letters as a black/white image -> fill.png
    python3 strokes.py      # waypoints.json (writing order) snapped to the letters' center lines -> strokes.json
    python3 gen.py          # -> hw-svg.html: paste it over <svg class="hw"> ... </svg> in ../index.html

waypoints.json lists the 15 strokes in writing order, in font units (y up is negative):
ב (roof and right side, base), ו, ט (left head and leg, base and bowl), י, ק (roof and tail, leg), א (diagonal, right arm, left leg),
ד, ל, ה (roof and right leg, left leg). ב ו ל ה come from the Lev HaHermon title; ט י ק א ד were drawn new.
