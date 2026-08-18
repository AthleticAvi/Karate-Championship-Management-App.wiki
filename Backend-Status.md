A brief of what the backend actually does today, written against the merged code rather than intent. Last audited 19 August 2026.

The companion page [What is Karate Kumite, and what are the Rules](What-is-Karate-Kumite,-and-what-are-the-Rules) is the domain truth. This page records how much of it is built — and, at the bottom, **where the two disagree**. Those disagreements need a decision; they are not bugs anyone has agreed to yet.

# What is built

## A match runs and ends by itself

A match is created with exactly one RED and one BLUE fighter, validated before anything is written. Points and fouls are recorded per fighter. After every point, foul and disqualification a rules engine asks whether the match is over, and if it is, records the winner, the reason, and which rule decided it. No operator has to notice that a match finished.

The clock counts down from a configured duration, survives being reloaded from the database, clamps at zero, and can never be pushed backwards by a host clock adjustment.

## The rules engine

Two kinds of rule, each a separate class the container discovers and orders. Adding a rule is adding a class; no existing rule changes.

**Ending conditions** — in priority order:

| Order | Condition | Records |
|---|---|---|
| 10 | A fighter is disqualified | `DISQUALIFICATION` |
| 20 | A fighter reached the foul limit | `FOUL_LIMIT` |
| 30 | A fighter crossed the winning score | `POINTS_THRESHOLD` |
| 40 | The clock reached zero | `TIME_EXPIRED` |

Plus `KIKEN`, which is operator-initiated rather than detected, and `REFEREE_OVERRIDE`.

**Winner rules** — first to answer wins:

| Order | Rule | Decides |
|---|---|---|
| 10 | Disqualification | The opponent of the disqualified fighter |
| 15 | Foul limit | The opponent of the fighter who fouled out |
| 20 | Highest score | The fighter ahead |
| 30 | SENSHU | On level scores, whoever scored first |
| last | Draw | Nobody, when scores are level and neither ever scored |

**SENSHU is captured as it happens** — the moment of the first score — because it cannot be reconstructed afterwards. A point later corrected back to zero takes SENSHU with it.

Ending is idempotent: the first condition to fire owns the result, and a finished match cannot be scored against, forfeited or extended.

## Rule values are configuration

Nothing about the rules is hardcoded. All of it binds from `game.*` and is validated at startup:

| Setting | Default |
|---|---|
| `game.default-duration` | 120s |
| `game.optional-durations` | 90s, 180s |
| `game.winning-points` | 8 |
| `game.fouls-ending-match` | 4 |
| `game.clock-increments` | 10s, 30s |

## Fouls

The penalty stage is **derived** from the foul count, never stored alongside it: 1→CHUI1, 2→CHUI2, 3→CHUI3, 4→HANSOKU_CHUI, 5→HANSOKU, 6→SHIKKAKU. At the default limit of 4 the match ends at HANSOKU_CHUI.

Removing a foul is allowed while its stage carried no consequence, and refused once it did — unwinding a point the opponent has since built on, or a disqualification that already ended the match, is guesswork. The referee's route in that case is an override, which records why.

## Room for human judgement

* **Disqualification** and **KIKEN** (forfeit) — operator-initiated, immediate.
* **Referee override** — replaces the result, and the reason is **required**. What the rules engine had decided is preserved alongside it, and survives any number of later corrections. Refused on a match that has not started.
* **Adding time** — 10s or 30s, allowed while running or paused, refused on a finished match, and every addition is recorded with the amount, the time and who did it.

Every one of these records an actor as a caller-supplied name. That field is exactly where an authenticated identity goes once security exists.

## The API

`/api/kumitegame`

| Method | Path |
|---|---|
| POST | `/` |
| GET | `/{gameId}` |
| PUT | `/{gameId}/add-point?color&pointType` |
| PUT | `/{gameId}/remove-point?color&pointType` |
| PUT | `/{gameId}/add-foul?color` |
| PUT | `/{gameId}/remove-foul?color` |
| PUT | `/{gameId}/update-winner/{color}` |
| PUT | `/{gameId}/disqualify/{color}` |
| PUT | `/{gameId}/kiken/{color}` |
| PUT | `/{gameId}/override-winner` |
| PUT | `/{gameId}/add-time` |

`/api/players` — POST, GET `/{playerId}`, DELETE `/{playerId}`.

Every mutation answers with the whole updated match, so a scoreboard never needs a follow-up read. Errors are RFC 9457 problem details. Requests are validated at the boundary and rejected as 400 with a per-field breakdown.

## Data and concurrency

Fighters are stored once, in their own collection, and the match references them by id — there is no second copy to fall out of step. Both documents carry a version, so two referees scoring at the same instant cannot silently lose a point; the loser re-reads and re-applies, and only a genuinely exhausted retry surfaces as a conflict.

# What is not built

* **Lifecycle endpoints** — `startGame`, `pauseGame`, `resumeGame`, `endGame` exist in the service and are tested, but have no HTTP mapping yet.
* **A pushed clock.** Time expiry is *noticed* on the next scoring event, not pushed. A match left untouched past its duration stays open until something asks. Closing that gap needs the clock to emit events, which is also what a live scoreboard will need.
* **WebSocket / real-time push** to a scoreboard.
* **Security** — no authentication, no authorisation, no identity. Every endpoint is open to anyone who can reach the port.
* **The championship layer** — groups, brackets, schedules, standings. The whole second half of the [Home](Home) plan.
* **A frontend.**

# Where the code and the rules page disagree

Each of these is a decision, not an oversight. Listed so they are chosen deliberately rather than discovered later.

1. **HANSOKU.** This wiki says HANSOKU is *disqualification from the bout*. The code treats it as a stage that awards points to the opponent, following the wording of issue #70. Both cannot be right.
2. **The winning score is treated as an absolute, not a lead.** The code ends the match when a fighter *reaches* 8. This wiki says both "score 8 points first" and "clear lead of eight points when the time is up" — the second is a margin, which is what the WKF actually uses. If a lead is intended, the condition needs the difference, not the total.
3. **KIKEN awards no points.** This wiki says the fighter who appeared "receives 8 YUKO points and is declared a winner". The code declares the winner without touching the score, so the recorded result shows 0–0 with a KIKEN reason.
4. **Informal warnings do not exist.** This wiki lists six (out of bounds, pushing, grabbing, wasting time, violence, disrespect) and says they cost the offender SENSHU. The code has no concept of an informal warning and never removes SENSHU as a penalty.
5. **Injury is not an ending condition.** This wiki lists "can't continue due to injury" among the ways a match ends. In the code the nearest thing is KIKEN, which is a forfeit and carries a different meaning in the record.
6. **The referee panel is not modelled.** This wiki describes five officials with defined positions; the code accepts any non-empty list of names.
7. **The foul progression is internally inconsistent in the issues.** "CHUI up to three times" and "four fouls ends the match" fit together only if the 4th foul is HANSOKU_CHUI — which is what the code does, and what this wiki's own wording supports. It does mean HANSOKU and SHIKKAKU are unreachable by accumulation at the default limit, and arrive only through an explicit disqualification.
