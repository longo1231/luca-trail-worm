# Luca's Trail Worm

A snake game for learning to read. The worm eats letters to spell the twenty trail words
from Luca's Mianus River Park trail-finder map.

**Play:** <https://longo1231.github.io/luca-trail-worm/>

Everything lives in one file — `index.html`. No build step, no dependencies, no network calls.
Open it locally by double-clicking it, or serve it and add it to an iPad home screen.

## The three games

| Game | What Luca sees | What it practises |
|---|---|---|
| **Spell it** | The word, with the letters greyed in | Letter order, letter shapes |
| **Listen** | An emoji and empty boxes; the word is spoken | Recalling spelling from sound |
| **Find it** | Four wooden trail signs, each with a whole word | Whole-word recognition |

Eat the right letter and the worm grows, the letter is read aloud, and the next box lights up.
Eat a wrong one and it buzzes and shrinks two segments — it never dies, never ends, and there
is no score or timer. Finish a word and it gets stamped off the "Words to find" checklist,
which is a copy of the one on his paper map. Stamp all twenty and it's the Adventure Pro trophy.

## The words

map · park · trail · river · road · loop · hill · oak · pine · field
deer · brook · dam · rock · cave · pier · east · west · dog · bike

## Controls

Arrow keys or WASD, a swipe anywhere on the board, or the big on-screen d-pad.
Space pauses; Escape pauses. The worm wraps around the edges instead of crashing.

## Grown-ups panel (⚙️)

Worm speed, how many wrong letters appear (2/3/4), lowercase vs UPPERCASE, speech on/off,
sound effects on/off, and a "helper glow" that rings the correct letter after 11 seconds of
being stuck. Progress and settings are saved to `localStorage` on the device.

## Design notes

Guardrails carried over from `luca-number-quest`: adventure not school, short sessions,
world-building rewards rather than points and streaks, nothing that can be lost, and
touch-friendly on iPad. See [DESIGN.md](DESIGN.md) for the full design.

## Local preview

```
python3 -m http.server 4174
```

Then open <http://localhost:4174>. Speech and `localStorage` both behave better over
`http://` than `file://`.

## Deploy

GitHub Pages serves `main` from the repo root. Pushing to `main` publishes.
`.nojekyll` is present so Pages serves the files as-is.
