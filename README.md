# dealt-to-the-dealer

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/vivekanope123/dealt-to-the-dealer/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/vivekanope123/dealt-to-the-dealer/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

**Every card you throw away lands in the dealer's hand — accuse him and snatch it back.**
End your turn with cards unplayed and they fly across the felt, face up, into his grinning
hand — then he plays up to two of *your* cards back at you, starting with the one flagged
HE PLAYS THIS NEXT. Click any card in his hand to snatch that exact card back before he
uses it. **24 tables, 120 cards, 8 bosses.**

A complete card campaign in one static page: no build step, no network, no assets — every
card, parlour and dealer is painted on canvas and every sound is synthesised with WebAudio.

## The hook: your discards arm the dealer

- **Unplayed = his.** At end of turn every card left in your hand is dealt into the dealer's
  hand, shown face-up with a red YOURS! tag. He plays the two strongest back at you.
- **FEED (F, then click)** — throw a card away deliberately: +1 Wax, draw 1, and he gets it.
  Feeding him a 4-damage Spark to afford a 35-damage Sun in a Sleeve is the whole game.
- **Starve him** — play your whole hand and his hand stays empty. Exhaust cards vanish
  forever and can never be dealt to him. Suit combos (3 of a suit in a turn) pay bonus damage.
- **ACCUSE (click his hand, 1 Wax, once a turn)** — point at one card he is holding and
  snatch *that* card straight back out of his hand, before he plays it at you (A snatches
  the strongest). His stolen hand sits huge and face-up across the top of the table, the
  card he plays next flagged, his arm reaching in to grab the rest.

## The campaign

- **24 tables across 4 parlours** on a painted map — the Velvet Cellar, the Drowned Casino,
  the Thorn Conservatory, the Last Parlour — with shops and 12 strange events between fights.
- **120 cards in 6 suits that play differently** — Ember 🔥 burns +3, Tide 🌊 draws on
  play, Thorn 🌿 always poisons, Coin 🪙 mints gold, Moon 🌙 weakens, Bone 🦴 grave-heals —
  20 per suit, three rarities, painted suit medallions, exhaust finishers. The Codex shows
  36 named cards face-up. Draft 1 of 3 after every table; your deck persists and grows.
- **8 bosses, every 3rd table, each bending the hook** — the House Cat steals from your hand,
  Madame Zero taxes your first card, the Collector doubles borrowed damage, the King of
  Discards heals from your discards, the Mirror Dealer copies your best card, Lady Entropy
  shuffles your costs, the Final Croupier plays 3 of your cards, and the House Itself does
  all of it. Bosses enter Phase II at half health.
- **16 named dealers** with telegraphed intents (8 intent types), **24 relics**, **24
  achievements**, 4 difficulties (Story → The House), a full Codex, win and loss screens,
  endless mode after table 24, and keyboard play (1–7 play, F feed, E end turn, C codex).
- `?shot=table|map|boss|codex` poses dense gameplay scenes for screenshots.

## Run it

```sh
node serve.ts          # then open http://localhost:8080
```

Hand in / build the dossier the way the grader does:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000) · AI agents build software for cash rewards</sub>
