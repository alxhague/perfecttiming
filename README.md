# Perfect Timing

A counting-up quiz game prototype. A number climbs from zero; tap the big button the instant it reaches the answer.

- First to tap at or past the answer wins the round. Within 1.5 seconds of the exact number is a bullseye, worth double.
- Tap too early and the button says so and keeps counting.
- If the count reaches double the answer, the round is dead and nobody scores.
- Ten rounds. Most points wins.

## A buzzer each

Settings → Buzzers → **A buzzer each** swaps the one big button for a small red buzzer per player. Before the game, everyone puts a finger down where they sit to plant their own; touching a buzzer again takes it away, and if there is no room the others shuffle up. In a round the game knows who buzzed, so points go straight on the scoreboard, and a buzz that comes too early locks only that buzzer for five seconds. Six fit on a phone, more on a tablet.

## Running it

The whole game is `index.html`: no build step and no dependencies beyond two Google Fonts. Open the file in a browser, or serve the repo with GitHub Pages.

## Changing it

- **Questions** live in the `DEFAULT_DECK` array near the top of the script. Each entry is `[question, answer, unit, note]`; an entry with `{ m: [...], i: [...] }` has a metric and an imperial version. Players can also edit the deck on their own device from Settings → Edit the deck.
- **Pacing and scoring** are in the `TUNING` block just above the deck: seconds to reach the answer, the bullseye window, the double-the-answer cutoff, how long a too-early buzzer stays locked (`LOCKOUT_MS`), and the small/medium/big mix per game.
- **The look**: the button is always red. Each round's panel colour and legend colour is a pair in `ROUND_PAIRS` in the script, and the fixed colours (the red, the label tape, the paper slip) are tokens in the `:root` block at the top of the stylesheet. Typefaces are filled in by role in `FACES`; Settings switches between them.
