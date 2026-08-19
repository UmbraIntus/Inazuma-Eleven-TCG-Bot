# ⚡ Inazuma Eleven TCG

**A football card-collecting game played on Discord, with real-time tactical matches rendered in the browser.**

Players collect cards, build squads, trade on a player-driven market and then play each other in a turn-based match engine - passing, dribbling, special moves, penalties — over a live WebSocket connection. Everything around the match (economy, packs, market, ranking, tournaments, campaign) is driven by Discord slash commands.

🇵🇱 [Polska wersja tego dokumentu →](README.pl.md)

<p align="left">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/discord.py-2.5-5865F2?logo=discord&logoColor=white" alt="discord.py">
  <img src="https://img.shields.io/badge/FastAPI-WebSockets-009688?logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/PostgreSQL-Tortoise%20ORM-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/tests-386%20passing-success" alt="Tests">
  <img src="https://img.shields.io/badge/code-~43k%20lines-informational" alt="Size">
</p>

---

## Table of contents

- [What this project is](#what-this-project-is)
- [Screenshots](#screenshots)
- [Features](#features)
- [Architecture](#architecture)
- [Engineering highlights](#engineering-highlights)
- [Testing](#testing)
- [Tech stack](#tech-stack)
- [Project scale](#project-scale)
- [Running it](#running-it)

---

## What this project is

A live, multiplayer game running on a Discord server, built and maintained solo over several months. It is deliberately split into two products that share one rulebook:

1. **A Discord bot** — 27 command modules covering the whole meta-game: earning currency, opening packs, building a squad, trading cards, climbing the ELO ladder, running multi-phase tournaments, levelling a custom player.
2. **A real-time match server** — a FastAPI + WebSocket application serving a single-file JavaScript client. Two players open a link, see the same pitch, and play a turn-based tactical match: 11 v 11, positional movement, elemental match-ups, stamina, technique points, special moves, chained combos, goalkeeper duels, fouls and penalty kicks.

The interesting part, from an engineering point of view, is not the feature count — it's that a game with this many interacting systems stays testable. The rules live in one place, the AI opponent uses the *same* resolver functions a human click uses, and balance changes are accepted or rejected on measured evidence rather than intuition.

---

## Screenshots

> _Replace the placeholders below with your own captures._

| Match in the browser | Squad builder |
|---|---|
| ![Match](docs/screenshot-match.png) | ![Team](docs/screenshot-team.png) |

| Pack opening | Tournament bracket |
|---|---|
| ![Packs](docs/screenshot-packs.png) | ![Tournament](docs/screenshot-tournament.png) |

---

## Features

### ⚽ The match engine

The core of the project. A turn-based tactical football match played by two humans (or a human and the AI) in a shared browser view.

- **Positional 11 v 11 pitch** — every player has coordinates that update each turn according to their formation slot and tactical role (push up, hold the line, track the ball, cut inside, invert…). Roles are configured in `roles.json`, not hardcoded.
- **Attacking options** — short pass, through ball, lob, dribble, shot, and chained combination shots.
- **Defensive reactions** — interception, tackle, block, goalkeeper save — each resolved as an opposed roll with the defender getting a genuine decision window.
- **Resource systems layered on top** — stamina drain, Technique Points spent on special moves (*hissatsu*), team Momentum, Energy, and Summons (temporary stat multipliers with a duel-winning "joker").
- **Elemental rock-paper-scissors** — Fire › Wood › Wind › Mountain › Fire, applied to duel power.
- **Chemistry & passives** — squad synergy from clubs/nationalities/elements, per-card rolled passives, coach passives, formation bonuses.
- **Fouls, penalties, half time, substitutions, walkovers, replays.**
- **Matches survive a server restart** — full match state is serialised to disk and rehydrated.

### 🎮 Game modes

| Mode | Description |
|---|---|
| **Ranked match** | Player vs player with ELO, rewards and anti-farming protections |
| **Bot match** | Play against the AI, choose the opponent club and a difficulty/strength multiplier |
| **Battles** | A campaign map of AI challenges with unlock progression, squad requirements and per-level rewards |
| **Penalty shootout** | A standalone mode with its own web page, rules and daily reward cap |
| **Tournaments** | Multi-phase events: qualifiers → groups → knockout bracket, with a public web bracket |

### 🃏 Collection & economy

- **309 player cards** and **14 coaches**, with rarity tiers, event templates and card art generated server-side with Pillow.
- **9 pack types** with weighted contents, weekly opening limits and unopened-pack inventory.
- **99 special moves (hissatsu)**, **43 passives**, **45 items** as separate collectibles.
- **Player-driven marketplace** — list duplicates, buy from others, price history per card.
- **Duplicate waiting room** — reroll passives on duplicate cards or mass-sell them.
- **SBC (Squad Building Challenges)** — trade in squads matching a set of constraints for rewards; one-off and repeatable variants.
- Daily quests, login calendar, achievements, promo codes, minigames, coordinators (timed buffs).

### ⭐ MyStars — your own player

Create a custom footballer, level them up with XP earned in matches, spend skill points across five stats, pick an element, a summon, a perk and equip special moves. The character is converted into a regular card on the fly, so it plays by exactly the same rules as every other card.

### 🌍 Localisation

Full English/Polish support. A hard project rule keeps this clean: **the logic layer never returns text.** `core/`, `ai/`, `match_engine/` and `movement.py` return structured data; only the Discord layer turns it into a localised string.

---

## Architecture

```mermaid
flowchart TB
    subgraph discord["Discord layer — presentation only"]
        cogs["27 cogs<br/>slash commands, embeds, views"]
    end

    subgraph logic["Logic layer — pure, no Discord, no I/O"]
        core["core/<br/>economy · market analysis · pack limits<br/>squad rules · tournaments · battles · quests"]
    end

    subgraph engine["Match engine — one rulebook"]
        me["match_engine.py<br/>duels, passes, shots, resources"]
        mv["movement.py<br/>positioning, tactical roles"]
        ai["ai/bot.py<br/>AI opponent — inputs only"]
    end

    subgraph server["Match server"]
        fastapi["FastAPI + WebSocket<br/>match_server.py"]
        client["Single-file JS client<br/>match_page.html"]
        store["match_store<br/>crash-safe state"]
    end

    db[("PostgreSQL<br/>Tortoise ORM")]
    json[("JSON game data<br/>cards · hissatsu · passives<br/>formations · roles · packs")]

    cogs --> core
    cogs --> db
    cogs -->|"REST: create match"| fastapi
    core --> db
    fastapi --> me
    me <--> mv
    ai --> me
    ai --> mv
    fastapi <-->|"WebSocket: state broadcast"| client
    fastapi --> store
    me --> json
    core --> json
```

### The layering rule

| Layer | May do | May **not** do |
|---|---|---|
| `cogs/` | Discord I/O, embeds, views, localisation | Compute game outcomes |
| `core/`, `ai/`, `match_engine/`, `movement.py` | Rules, maths, decisions | Know about Discord, produce user-facing text |
| `match_server.py` | Transport, session, orchestration | Own a second copy of the rules |

This is what makes the project testable at all: 386 tests run against the logic layer with no bot, no database and no network.

---

## Engineering highlights

These are the decisions I'd actually want to talk about in an interview.

### 1. The AI opponent has no rules of its own

`ai/bot.py` produces **inputs only** — who to pass to, which way to dribble, which technique to spend TP on. It never computes outcomes. Whether a pass connects, whether a shot goes in, how much ground a won dribble gains: all of that stays in `match_engine.py`, and the bot calls exactly the same functions a human click calls.

The bot's *evaluation* also reuses engine predicates (`is_offside`, `intercept_reach`, `can_player_shoot`, `get_pass_candidates`) instead of approximating them. The payoff: fixing an interception formula fixes it for humans and the AI on the same day, and the AI can never drift into playing by an outdated rulebook.

Difficulty levels are **weights, not separate bots** — the same decision path with a different chance of deliberately choosing a worse option. Three copies of "easy / medium / hard" logic would have diverged after the first balance change.

### 2. Balance changes are measured, not asserted

Every non-trivial AI change went through a head-to-head harness: 100–200 matches per variant, identical squads, sides swapped, with the noise floor (2σ) computed before reading the result.

This repeatedly killed changes that *looked* obviously correct. One example, straight from the balancing notes: giving the AI a team-wide tactical shape in a neutral 0:0 game state produced **+29 with one squad, +15 with a second and −41 with a third** — same formation in all three, so the "improvement" was really an overfit to one set of cards, well inside a ±40 spread. It was rejected and neutral state stayed on the plain `balance` role.

The reverse case: rebuilding the bot's pass evaluation (four separate modelling bugs, including risk being summed over *all* defenders when the engine only ever contests with one) produced **+30, +34, +19 and +28 across four different squads** — consistent enough to keep.

It also caught an emergent exploit. After the fix, the bot discovered lob passes were disproportionately strong — not because of the numbers, but because a lob resolves immediately and *skips the defender's reaction phase entirely*. The bot had found the one action that switches the opponent off. Rather than nerfing the number invisibly, the penalty was tuned against measured usage (45 → lob used 24.7% of the time, all three pass types still visible, bot still measurably stronger) and documented with the condition under which it should be removed.

### 3. Data, not code

Behaviour that designers tune lives in JSON — tactical roles (`roles.json`), summon multipliers (`summon.json`), formations, pack contents and weights, campaign definitions (`battles.json`), SBC requirements. This started as a bug fix: summon multipliers existed *both* as an if/elif ladder in the engine and in `summon.json`, and they had silently diverged — the bot advertised ×1.5 while the match calculated ×1.25.

Every loader follows the same contract: a missing or corrupt file **never crashes the engine**. It falls back to the previously hardcoded values, and invalid entries are rejected loudly on load (unknown stat name, non-numeric multiplier) rather than silently doing nothing at runtime.

### 4. Anti-abuse as a first-class system

A live game with an economy attracts the obvious exploits, so each has a dedicated, tested module:

- **ELO farming** — every ranked match is recorded under a *sorted player-pair key*, so alternating A–B, A–C, A–B doesn't reset the counter the way a naive "same opponent twice in a row" check would. Repeat pairings and passive losers get their rewards scaled down, and the reason is stored on the record for auditability.
- **Market collusion** — `core/market_watch.py` derives conclusions from sale timing and price position within a card's own range: something listed at the floor and bought within five minutes means somebody was waiting with a finger on the button. It also flags one-directional trade pairs.
- **Macro/bot detection** — a captcha that fires on a rolling command counter, with escalating warnings and a temporary lockout.
- **Match abandonment** — three missed turns is a walkover; repeat offenders inside a 24h window take an extra ELO penalty on top of the loss, because the first disconnect is bad luck and the third is a habit.
- **Rate limits** — weekly pack caps and daily reward caps that reset by wall-clock date in a single timezone, so a bot that was offline all Sunday still resets correctly.

### 5. Authentication: from "something you have" to "who you are"

Match links originally carried a token. A token is *something you have* — and something you have can be handed to someone else. Pasting the URL to a friend let them play as you, and the server had no way to tell the difference.

The fix was Discord OAuth2 with the **narrowest possible scope** (`identify` — ID, name, avatar; no email, no account access, no privileged-scope review needed). Identity is proved by Discord; the proof is an HMAC-signed cookie that stays in the browser and **does not travel with the link**.

It degrades gracefully: without a complete set of environment variables, `enabled()` returns `False` and the server behaves exactly as before. Deploying the code and configuring the OAuth app don't have to happen in the same minute, and local development doesn't need an HTTPS certificate.

### 6. Tournaments: measuring your own presence, not your opponent's absence

Multi-phase tournaments (qualifiers → groups → bracket) need to auto-close rounds when players don't show up. The naive approach — count unanswered invitations — is exploitable: send ten invites and walk away, and your opponent's "absence" is on record.

So the system inverts it. Players declare **availability windows** ("I'm at my computer for the next hour"). Declaring ten windows in a row still just describes one present player and harms nobody. A player who declared nothing all round loses by walkover; a player who declared but never got matched loses nothing.

Squads are also **frozen at registration** and can only be re-submitted at the start of a new phase — otherwise players swap teams between rounds and the tournament stops measuring anything.

### 7. Pragmatic schema decisions

Tortoise's `generate_schemas()` creates *missing tables* but does not add columns to existing ones. On a live database, adding a field to the `User` model breaks every command that touches a user profile until somebody runs a manual `ALTER TABLE`.

So new per-user counters that arrived after launch (SBC cooldowns, daily penalty counts) live in their own small tables instead. Where a JSON column *is* the right call — a handful of numbers always read together for a single player, like campaign progress — that's the deliberate choice, and it's documented as such at the field.

Similarly, an optional feature module is guarded by a feature flag *at the model level*: declaring the columns unconditionally meant Tortoise put them in every user `SELECT`, so a database without them broke every profile command — for a cosmetic feature that wasn't even in use.

### 8. Crash-safe live matches

A match spans many HTTP requests and can last a long time. `match_store` serialises the full engine state to disk, so a server restart mid-match doesn't destroy the game. This constraint shows up inside the engine too: buffers that hold back information from the defending player (see below) are dataclass fields rather than local state, precisely because only dataclass fields survive serialisation.

### 9. Fixing information leaks in the UI

A subtle one worth including: the debug panel printed shot power and critical-strike status **the moment the shot was taken** — before the defender chose whether to spend TP on a save. The defending player could read the outcome-relevant numbers and make a perfectly informed decision.

The fix buffers those log lines from the moment a shot starts and flushes them only once the action is fully resolved (save, block, or phase end) — across all three request boundaries a single shot can span.

---

## Testing

**386 tests across 16 suites**, all runnable without a Discord token, a database or a network connection.

| Suite | Covers |
|---|---|
| `test_match_engine.py` | Duels, passes, shots, resources, summons, fouls |
| `test_bot.py` / `test_bot_serwer.py` | AI decisions and AI-vs-server turn pacing |
| `test_duel_golden.py` / `test_positioning_golden.py` | Golden-file regression snapshots of duel and positioning output |
| `test_battles.py` | Campaign unlocks, squad requirements, rewards |
| `test_tournament.py` / `test_tournament_service.py` | Pairing algorithms, phase transitions, walkovers |
| `test_ranked_limits.py` | ELO anti-farming rules |
| `test_market_watch.py` | Price analysis and collusion signals |
| `test_match_auth.py` | OAuth flow, cookie signing, tampering |
| `test_pack_limits.py`, `test_penalties.py`, `test_squad_rules.py`, `test_sell_originals.py`, `test_penalty_locales.py` | Limits, rules and locale completeness |

Two testing choices worth noting:

- **Golden files.** `golden_duels.json` and `golden_positions.json` pin the engine's output for a fixed set of inputs. Any accidental change to a formula shows up as a diff instead of as a player complaint three weeks later.
- **Regression tests are verified by breaking them.** When a fix lands, the old code is re-injected to confirm the new test actually fails against it. A regression test that passes both before and after the fix is testing nothing.

---

## Tech stack

| Area | Technology |
|---|---|
| Bot | Python 3.10+, `discord.py` 2.5 (slash commands, cogs, views, modals) |
| Match server | FastAPI, Uvicorn, native WebSockets |
| Database | PostgreSQL via Tortoise ORM (async) |
| Auth | Discord OAuth2 (`identify`), HMAC-signed session cookies |
| Frontend | Single-file vanilla JS + CSS client (~6k lines), no framework, no build step |
| Image generation | Pillow — card rendering, rank cards, campaign maps, pack reveals |
| Game data | JSON, hot-loadable, validated on load |
| Deployment | Linux VPS, nginx + certbot (HTTPS), bot and match server on one host |

---

## Project scale

| | |
|---|---|
| Python | ~43,300 lines |
| Frontend (HTML/CSS/JS) | ~7,600 lines |
| Tests | 386, across 16 suites (~7,200 lines) |
| Discord command modules | 27 |
| Logic modules (`core/`) | 23 |
| Player cards | 309 |
| Special moves / passives / items | 99 / 43 / 45 |
| Formations / coaches / pack types | 8 / 14 / 9 |
| Languages | English, Polish |

---

## Running it

The repository ships without secrets. Configuration is entirely environment-based:

```
BOT_TOKEN               Discord bot token
DB_URL                  PostgreSQL connection string
MATCH_SERVER_URL        Internal address of the match server (loopback in production)
MATCH_PUBLIC_URL        Public HTTPS address players see in match links
DISCORD_CLIENT_ID       OAuth application ID     (optional — OAuth disables itself without it)
DISCORD_CLIENT_SECRET   OAuth application secret (optional)
MATCH_SESSION_SECRET    Signing key for session cookies
```

Two processes:

```bash
uvicorn match_server:app --port 8000
```

```bash
python main.py
```

Local development uses `.env.local`, which overrides `.env` and is git-ignored — so running the bot from an IDE, from the CLI or from the helper script all behave identically, and a locally-started bot can never post production links.

---

## Notes

This is a personal project, developed and operated solo: game design, engine, backend, frontend, art pipeline, balancing, deployment and live support. Source code is kept private — this document is the tour. Happy to walk through any part of it in detail.
