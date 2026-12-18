# Velvet Trick

[![make.fun bounty](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/sore-gustian/makefun-best-card-game/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/sore-gustian/makefun-best-card-game/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

A candlelit trick-taking card duel built for the make.fun bounty
[Make the best card game](https://make.fun/bounty/best-card-game-20261218-0000).

You sit across a green velvet table from Madame Vesper, the sharpest hand
in the house, and play tricks with a deck that exists nowhere else: four
invented suits — Ember, Tide, Thorn and Star — thirteen ranks each, plus
one wild Fool who beats every card on the table. Trump is redrawn every
round, so the suit that saved you last hand may be worthless in the next.
Follow the led suit if you can; trump beats the led suit; the Fool beats
trump. Winning a trick captures both cards and their points — aces and
faces carry the money, low cards are kindling — and both players draw
back up while the deck lasts, so a round runs far longer than the seven
cards you start with. Sweep every trick in a round for a 25-point grand
slam. First to 150 takes the house.

Vesper is no random discarder. She wins tricks with the cheapest card
that does the job, refuses to waste the Fool on a cheap trick, ducks
under your winners while shedding her least valuable legal card, and
leads strong off-suit cards to drain your trump. Beating her is about
counting points, not just winning tricks: sometimes the right play is
letting her take a worthless trick while your ace waits for a richer one,
and sometimes it is spending the Fool early to steal a trick stuffed
with points before she can protect it.

Every card face is a small inline-SVG painting drawn by the game's own
code — pip layouts for number cards, robed Jacks, Queens and Kings with
crowns and jewels, a haloed Ace, and the Fool in his three-pointed hat.
The table, candle glow, gold-foil card backs and spark bursts are CSS and
canvas; the shuffle, deal, chime and sting sounds are synthesized
WebAudio. No images, no libraries, no network requests: one HTML file.

## Play

Open `game/index.html` in a desktop browser, or serve the folder:

```sh
npx serve game
```

- **Click a card** — play it (legal cards glow; the rest dim)
- **← →** or **A / D** — choose a card, **Enter** plays it
- **M** — mute

## Screenshots

- `screenshots/1-table.jpg` — mid-trick: Vesper has led the Queen of
  Ember, trump is Star, and your fan shows the choice — follow suit,
  trump with the King of Star, or spend the Fool
- `screenshots/2-title.jpg` — the title screen and rules
- `screenshots/3-win.jpg` — the house is yours
- `screenshots/4-loss.jpg` — Madame Vesper keeps the house

## License

MIT — see `LICENSE`.
