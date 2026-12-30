# Flip 7 odds tracker

Play it here: https://jasude.github.io/flip7/

`index.html` is a phone web app for the card game Flip 7. One phone tracks the table: tap each card as it is flipped to see the current player's bust chance, the odds of every next card, and running scores to 200.

House rules, each optional under House rules: everyone is dealt one card to start, a turn lasts until you stay or bust, and a Flip 7 scores +15 without ending the round, Freeze or Flip Three can be used on players who already banked, and being frozen by someone else scores 0 unless a Second Chance cancels it (freeze yourself to bank). The Show setting hides the odds and card counts, leaving a plain scorekeeper.

Under Game, Players and seats, players can be reordered or leave at any time and new ones can join between rounds.

It is a single file with no build step. Open it in any browser. The game in progress is saved on that phone.

Test: `node test.js` (needs Playwright).
