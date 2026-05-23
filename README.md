# Count With Me! 🎈

A tiny, friendly numbers game for very young children (around age 3) to learn
the numbers **1–10**, with a one-tap toggle to extend up to **1–20**.

It's a single self-contained `index.html` — no build step, no dependencies, no
server. Just open the file in any modern browser (works offline too).

## How to play

Open `index.html` and pick a game:

- **🔢 Learn the Numbers** — Tap a number to see the numeral, watch that many
  objects appear, and hear it counted aloud. Tap anywhere for the next one.
- **🍎 Count the Things** — A pile of objects appears; tap each to count it,
  then celebrate the total.
- **🌟 Find the Number** — Hear a number and tap the matching one. The quantity
  is shown too, so kids can count to check. Wrong taps are gently encouraged,
  never penalized.

A **1–10 / 1–20** toggle on the home screen applies to all three games.

## Design notes

- **Audio-first**: everything is spoken via the browser's built-in
  `speechSynthesis` API, since players can't read yet.
- **Symbol ↔ quantity**: the numeral always appears alongside that many objects.
- **No fail states**: every interaction is rewarding; nothing is ever "wrong."

## Tip

Voice quality depends on your system. On macOS, download a richer voice under
**System Settings → Accessibility → Spoken Content → System Voice**.
