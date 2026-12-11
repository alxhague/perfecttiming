# Perfect Timing

A counting-up quiz game prototype. A number climbs from zero; tap the big button the instant it reaches the answer.

- First to tap at or past the answer wins the round. Within 1.5 seconds of the exact number is a bullseye, worth double.
- Tap too early and the button says so and keeps counting.
- If the count reaches double the answer, the round is dead and nobody scores.
- Ten rounds. Most points wins.

## A buzzer each

Settings → Buzzers → **A buzzer each** swaps the one big button for a red buzzer per player. Before the game, everyone puts a finger down where they sit to plant their own; touching a buzzer again takes it away. Buzzers are as big as the screen allows: two on a side of a phone are large, and a third makes them all smaller so it can fit. Six fit on a phone, more on a tablet. In a round the game knows who buzzed, so points go straight on the scoreboard, and a buzz that comes too early locks only that buzzer: its cap goes dark, and the red sweeps back round it as it cools down. The lockout is five seconds unless Settings → Lockout says otherwise, anywhere from three to ten.

## Running it

The whole game is `index.html`: no build step and no dependencies beyond two Google Fonts. Open the file in a browser, or serve the repo with GitHub Pages.

## Changing it

- **Questions** live in the `DEFAULT_DECK` array near the top of the script. Each entry is `[question, answer, unit, note]`; an entry with `{ m: [...], i: [...] }` has a metric and an imperial version. Players can also edit the deck on their own device from Settings → Edit the deck.
- **Pacing and scoring** are in the `TUNING` block just above the deck: seconds to reach the answer, the bullseye window, the double-the-answer cutoff, how long a too-early buzzer stays locked by default and the range Settings offers (`LOCKOUT_SECS`, `LOCKOUT_MIN`, `LOCKOUT_MAX`), and the mix of answers per game (`PICK`): three of 30 or less, six between 31 and 999, and one of 1,000 or more, so most rounds are numbers people have a feel for.
- **The look**: the button is always red. Each round's panel colour and legend colour is a pair in `ROUND_PAIRS` in the script, and the fixed colours (the red, the label tape, the paper slip) are tokens in the `:root` block at the top of the stylesheet. Typefaces are filled in by role in `FACES`; Settings switches between them.
