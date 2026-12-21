# Tebak Harga Bareng

**Discipline: Freestyle** — Code Olympics Winter Championship 2026

A party price-guessing game: guess the market price of everyday Indonesian
goods (15 items — rice, chili, cooking oil, phone credit, and more) against
three AI bot rivals, over 5 rounds. Closest guess scores; exact guesses and
chaos rounds pay bonuses. One link, no install, plays in under a minute.

## Why it exists

Price guessing is a national pastime in Indonesia — everyone has an opinion
on what chili or cooking oil should cost this week. Tebak Harga Bareng turns
that argument into a fair, shareable contest: send a link, and everyone who
opens it plays *the exact same game* — same items, same bot scores — so the
winner is decided by judgement, not by luck of the draw. It is built to be
played on a phone, in a group chat, in under a minute.

## How to run

Open `index.html` in any modern browser. No build step, no dependencies,
no server, no network calls. (Also playable via the live link in the
submission.)

## How it works

- **Deterministic rooms.** A room seed in the URL drives a seeded RNG
  (mulberry32), so everyone opening the same link gets the identical item
  set *and* identical bot scores — a fair head-to-head.
- **Challenge links.** The share button embeds your score in the link;
  whoever opens it sees the target score and gets a win/lose verdict.
- **Daily mode.** A date-seeded set: the same five items for everyone, all day.
- **Bots with personalities.** Three rivals with different error profiles
  (cautious, wild, sharp) so rounds feel different without any server.
- **Chaos round.** Round 3 doubles the stakes: exact guesses pay 2,500
  instead of 1,250.
- **Sound.** Small WebAudio synth effects; no audio files.

## Main decisions

- **Single file, zero dependencies.** The whole game is one HTML file
  (~11.5 KB) so it runs anywhere — judges, phones, offline — with nothing
  to install and no keys or tokens anywhere in the code.
- **Determinism over a backend.** Fair multiplayer feel is achieved with a
  shared seed instead of a server: same link, same game, comparable scores.
- **Bounded input by design.** Guesses come from a range slider
  (Rp1.000–200.000, step 500), so an invalid guess is impossible; the
  optional player name is length-capped and HTML-escaped before rendering.
- **Local-first.** Scores and state live in the page; nothing to sign up for.

## Validation

- Syntax check passes; the file runs from a fresh checkout with no setup.
- Room determinism verified: two runs with the same seed produce identical
  rounds and bot scores.
- Bot balance checked with a 300-game simulation: a decent player guessing
  within ±10% of the true price beats the weakest bot in 297/300 games;
  exact guess scores 1,250 (2,500 in the chaos round).

## AI tools

Built with AI assistance (Muse) during the event window: game logic,
bot balancing (simulation above), and this README were drafted with the
agent; design choices and final review were human-directed. The build
happened 19–21 December 2026, inside the event's 72-hour window
(18 Dec 18:00 UTC – 21 Dec 18:00 UTC); the commit history shows the build
(greybox → v1 → v2 → submission cleanup).

## Team

Solo entry. (Registered email added at submission.)
