# Frostember Duel

An original, complete card game that plays offline in a desktop browser
from static files — no network requests, no external assets.

You are the Frostcaller. Kael, the Ember Warden (an AI opponent with a
real strategy: it looks for lethal, heals when low, shields against
threats, and hunts resonance bonuses), has challenged you to a duel of
suits: Ember 🔥, Frost ❄️, Storm ⚡ and Bloom 🌿.

## How to play

- Open `game/index.html` in a desktop browser (or run `node main.ts`
  and open `out/index.html`).
- Both duelists start at 30 HP with a 24-card deck and 5 cards in hand.
- Spend energy (3, growing to 5) on strikes, guards, mends, drains
  and surges. Shield absorbs damage; draw 1 card each turn.
- **Resonance:** your second card of the same suit in one turn gains +2.
- First duelist to 0 HP loses. Mouse or keys 1–7 to play, Space to end turn.

## Layout

- `main.ts` — Node 22 entry: verifies the game file and copies it to `out/`.
- `game/index.html` — the whole game (HTML/CSS/JS, self-contained).
- `screenshots/` — real renders of the game (title, table, victory, defeat).

## License

MIT — see `LICENSE`.
