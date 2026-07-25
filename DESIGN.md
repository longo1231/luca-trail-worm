# Luca's Trail Worm — design

## The idea

Luca loves the snake game. He also has a paper trail-finder map for Mianus River Park with
twenty adventure words to hunt for. This puts the two together: classic snake mechanics, but
the food is letters, and eating them in the right order spells a word off his map.

Snake is the right vehicle because the reward loop is already intrinsic — you eat, you grow,
you can see how well you're doing at a glance. Bolting reading onto that means the reading
practice rides along on a loop he already wants to play.

## What it is not

- No score, no timer, no streak, no lives.
- No death. Walls wrap. Running into your own tail does nothing.
- A wrong letter costs two segments and nothing else. The word is never lost.

A five-year-old who is *learning* to read will guess wrong constantly. Anything that punishes
a wrong guess turns the game into a test, and he stops guessing. So wrong guesses are cheap
and the only thing that accumulates is progress.

## Three modes, three skills

1. **Spell it** — the target word is shown with its letters greyed into the boxes. He copies.
   This is letter-shape recognition and left-to-right order.
2. **Listen** — the word is spoken aloud, boxes are blank, an emoji gives a picture clue.
   He has to hold the word in his head and pull the spelling out of it.
3. **Find it** — four wooden trail signs on the board, each carrying a whole word. He eats the
   one matching the spoken word and the picture. This is whole-word recognition, which is how
   sight words actually get learned.

Each word carries a stamp per mode, so there are sixty stamps to collect in total. The
checklist in the sidebar mirrors the "WORDS TO FIND" list on the paper map, circles and all,
and reflects whichever mode is being played.

## Mechanics

- 13×13 grid. Worm starts three segments long, heading east.
- Movement is grid-stepped, but rendering interpolates between cells so it glides. Segments
  crossing the wrap seam are snapped rather than interpolated, so the worm never draws a
  line across the whole board.
- Letter tiles are one cell; word signs are three cells wide and drawn as signposts on posts.
- Each round places exactly one correct tile plus 2–4 distractors. Distractors are drawn
  first from the other letters in the same word (the confusable ones), then from the pool of
  letters used across all twenty words. The correct letter is never duplicated, so there is
  always exactly one right answer.
- Tiles never spawn on the worm, on each other, within one cell of another tile, or within
  three cells of the head.
- The outer ring is decoration only — tiles never spawn there — so trees and rocks can sit on
  it without ever hiding a letter.
- "Find it" distractors are picked to be genuinely confusable: first words sharing the target's
  first letter, then words of the same length, then anything.

## Feedback

- Correct letter: rising two-note chime, gold particle burst, the worm flashes bright, the
  letter is spoken, the box fills green and pops.
- Wrong letter: low buzz, the board shakes, the worm drops two segments, that one tile jumps
  somewhere else, and the next box pulses. Nothing else changes.
- Word complete: fanfare, big confetti, and an overlay that says **"Say it out loud!"** with
  the word, the emoji, and a one-line trail fact. This is step 2 of the "How to play" on his
  paper map, so the app is explicitly asking for the same thing the map does.
- All twenty: trophy, "Adventure pro!" — step 4 on the map.

## Scaffolding

Speech is Web Speech API — the word on demand via the 🔊 button, each letter as it is eaten,
and the word plus its fact on completion. If he stalls for eleven seconds, a gold ring pulses
around the correct tile (switchable off).

Words display in lowercase by default because that is how they appear on his map, with an
UPPERCASE toggle for grown-ups.

## Constraints

Single HTML file. No dependencies, no build, no network calls, no external assets — the park
scenery is drawn with canvas paths rather than emoji so it renders identically on iPad Safari.
Progress lives in `localStorage` under `lucaTrailWorm.v1` and is additive, so new fields can be
added later without wiping what he has already earned.
