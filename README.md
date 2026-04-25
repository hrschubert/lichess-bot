<div align="center">

  ![lichess-bot](https://github.com/lichess-bot-devs/lichess-bot-images/blob/main/lichess-bot-icon-400.png)

  <h1>lichess-bot</h1>

  A bridge between [lichess.org](https://lichess.org) and bots.
  <br>
  <strong>[Explore lichess-bot docs »](https://github.com/lichess-bot-devs/lichess-bot/wiki)</strong>
  <br>
  <br>
  [![Python Build](https://github.com/lichess-bot-devs/lichess-bot/actions/workflows/python-build.yml/badge.svg)](https://github.com/lichess-bot-devs/lichess-bot/actions/workflows/python-build.yml)
  [![Python Test](https://github.com/lichess-bot-devs/lichess-bot/actions/workflows/python-test.yml/badge.svg)](https://github.com/lichess-bot-devs/lichess-bot/actions/workflows/python-test.yml)
  [![Mypy](https://github.com/lichess-bot-devs/lichess-bot/actions/workflows/mypy.yml/badge.svg)](https://github.com/lichess-bot-devs/lichess-bot/actions/workflows/mypy.yml)

</div>

> **This is a fork of [lichess-bot-devs/lichess-bot](https://github.com/lichess-bot-devs/lichess-bot) with added features for human-aligned neural network engines such as [Dala](https://github.com/hrschubert/dala-training). See [Added Features](#added-features) below.**

---

## Overview

[lichess-bot](https://github.com/lichess-bot-devs/lichess-bot) is a free bridge
between the [Lichess Bot API](https://lichess.org/api#tag/Bot) and chess engines.

With lichess-bot, you can create and operate a bot on lichess. Your bot will be able to play against humans and bots alike, and you will be able to view these games live on lichess.

See also the lichess-bot [documentation](https://github.com/lichess-bot-devs/lichess-bot/wiki) for further usage help.

## Features
Supports:
- Every variant and time control
- UCI, XBoard, and Homemade engines
- Matchmaking (challenging other bots)
- Offering Draws and Resigning
- Participating in tournaments
- Accepting move takeback requests from opponents
- Saving games as PGN
- Local & Online Opening Books
- Local & Online Endgame Tablebases

Can run on:
- Python 3.10 and later
- Windows, Linux and MacOS
- Docker

---

## Added Features

### Policy-Weighted Random Move Selection

The original lichess-bot always plays the single best move returned by the engine. This fork adds a `multipv_random` mode that instead **samples a move from a probability distribution**, making the bot play in a more human-like, varied way. Two selection methods are supported:

#### `policy` (recommended for lc0/Dala)

Uses the neural network's raw **policy head output** — the probability the network assigns to each legal move — as the sampling distribution. This is the most principled approach for engines like [Dala](https://github.com/hrschubert/dala-training), where the policy directly represents predictions of human moves at a given rating level.

Internally, lc0's `VerboseMoveStats` UCI option is enabled to retrieve per-move policy percentages (`P: xx.xx%`), which are then used as weights for `random.choices()`.

A `min_policy` threshold can be set to prune low-probability moves from the candidate pool before sampling. The highest-policy move is always retained regardless of the threshold, ensuring the bot never gets stuck with no candidates.

#### `score` (centipawn-weighted fallback)

Uses MultiPV centipawn evaluation scores as weights. Moves within `max_score_difference` centipawns of the best move are considered candidates, weighted linearly by their score. This works with any UCI engine but is a cruder approximation than true policy sampling.

### Configuration

Add or update the following section in your `config.yml` under `engine:`:

```yaml
engine:
  multipv_random:
    enabled: true
    selection: "policy"       # "policy" = neural network probabilities (lc0/Dala)
                              # "score"  = centipawn-weighted random (any UCI engine)

    # --- policy mode options ---
    min_policy: 5.0           # Minimum policy % for a move to be included as candidate.
                              # The highest-policy move is always kept regardless.
                              # Set to 0.0 to disable filtering.

    # --- score mode options ---
    multipv: 5                # Number of candidate moves to request from the engine.
    max_score_difference: 100 # Max centipawn gap from best move to still be a candidate.
```

**Notes:**
- `policy` mode requires an lc0-compatible engine (e.g. Dala weights via lc0). The engine must support the `VerboseMoveStats` UCI option.
- `score` mode works with any UCI engine that supports `MultiPV`.
- If `policy` mode fails to retrieve policy data (e.g. wrong engine), it falls back gracefully to playing the best move.
- Both modes are compatible with all existing lichess-bot features (opening books, tablebases, matchmaking, etc.).

---

## Steps
1. [Install lichess-bot](https://github.com/lichess-bot-devs/lichess-bot/wiki/How-to-Install)
2. [Create a lichess OAuth token](https://github.com/lichess-bot-devs/lichess-bot/wiki/How-to-create-a-Lichess-OAuth-token)
3. [Setup the engine](https://github.com/lichess-bot-devs/lichess-bot/wiki/Setup-the-engine)
4. [Configure lichess-bot](https://github.com/lichess-bot-devs/lichess-bot/wiki/Configure-lichess-bot)
5. [Upgrade to a BOT account](https://github.com/lichess-bot-devs/lichess-bot/wiki/Upgrade-to-a-BOT-account)
6. [Run lichess-bot](https://github.com/lichess-bot-devs/lichess-bot/wiki/How-to-Run-lichess%E2%80%90bot)

## Advanced options
- [Create a homemade engine](https://github.com/lichess-bot-devs/lichess-bot/wiki/Create-a-homemade-engine)
- [Add extra customizations](https://github.com/lichess-bot-devs/lichess-bot/wiki/Extra-customizations)

<br />

## Acknowledgements
Thanks to the Lichess team, especially T. Alexander Lystad and Thibault Duplessis for working with the LeelaChessZero team to get this API up. Thanks to [Niklas Fiekas](https://github.com/niklasf) and his [python-chess](https://github.com/niklasf/python-chess) code which allows engine communication seamlessly.

## License
lichess-bot is licensed under the AGPLv3 (or any later version at your option). Check out the [LICENSE file](https://github.com/lichess-bot-devs/lichess-bot/blob/master/LICENSE) for the full text.

## Citation
If this software has been used for research purposes, please cite it using the "Cite this repository" menu on the right sidebar. For more information, check the [CITATION file](https://github.com/lichess-bot-devs/lichess-bot/blob/master/CITATION.cff).
