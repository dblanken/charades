# Christmas charades

A Christmas charades game you play by passing one phone around. It has 90 cards, each with an acting tip.

## Play

Open `index.html` in any browser, or turn on GitHub Pages for this repo.

1. The actor taps the present and reads the secret card.
2. They start the timer. The word hides itself, so the phone can sit where everyone sees the clock.
3. Tap "They got it!" or "Give up", then pass the phone on.

Below the game you can choose which groups of cards to use, change the timer, and switch to two-team scoring.

## Edit the cards

The cards are in the `G` array near the bottom of `index.html`. Each one is `["Word", "Acting tip"]`.

If you add or remove cards, also change the count in the "See all 90 cards" label, and change `KEY` so games saved with the old deck start fresh.

## Tech

One HTML file with no JavaScript dependencies and no build step. The only outside request is for the Grandstander font from Google Fonts, and the page falls back to a system font without it.
