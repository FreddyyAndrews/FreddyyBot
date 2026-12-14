# FreddyyBot

FreddyyBot is a chess engine I wrote from scratch in C++23. It speaks the Universal Chess Interface (UCI) and played on Lichess as a bot, reaching a rating of around 1900 in bullet. It isn't hosted right now, but you can browse [its games on Lichess](https://lichess.org/@/FreddyyBot), more than 10,000 of them.

<p align="center">
  <img src="assets/checkmate.gif" width="600" alt="FreddyyBot playing out a checkmate against Stockfish on Lichess">
</p>

## How it works

- **Move generation:** legal move generation on a square-based board, checked with perft against published reference node counts.
- **Search:** negamax with alpha-beta pruning and iterative deepening, a quiescence search over captures, MVV-LVA move ordering, and a transposition table keyed by Zobrist hashes. The engine can ponder on the opponent's time in a separate thread.
- **Evaluation:** material plus piece-square tables, with a separate king table for the endgame, king safety, doubled pawns, and threefold repetition detection.
- **Time management:** each move's thinking time is based on the remaining clock and increment.

## Building

You need g++ with C++23 support (tested with g++ 13) and make. The tests also need GoogleTest, which on Ubuntu is `sudo apt install libgtest-dev`.

```sh
make          # builds build/bin/main
make run      # builds and starts the engine
make test     # builds and runs the test suite
```

## Usage

The engine reads UCI commands on standard input. Give it a position with `startpos` and a list of moves, or with a FEN string, then send `go` with the clock times in milliseconds:

```
uci
uciok
position startpos moves e2e4 e7e5
go wtime 10000 btime 10000 winc 0 binc 0
bestmove b1c3
position fen 6k1/5ppp/8/8/8/8/5PPP/R5K1 w - - 0 1
go wtime 10000 btime 10000 winc 0 binc 0
bestmove a1a8
```

A plain `go` assumes 30 seconds on each clock. The engine logs its input and output to `logs/app_log.txt`.

## Tests

`make test` runs 39 GoogleTest tests covering board state and move making (castling, en passant, promotion and undo), evaluation (mate in one and two, stalemate avoidance, king safety, doubled pawns, threefold repetition), square geometry, and perft to depth 6 from the starting position (119,060,324 nodes). Five more reference positions in `src/tests/perft_test.cpp`, up to 8,031,647,685 nodes, are commented out because together they take over half an hour to run.

## Performance

Measured on a MacBook Pro (M5, 24 GB) in a single thread, inside an Ubuntu 22.04 arm64 VM, built with g++ 11.4 at `-O3`.

**Move generation (perft).** Every result matches the published node count.

| Position | Depth | Nodes | Time | Nodes/sec |
|---|---|---|---|---|
| Starting position | 6 | 119,060,324 | 5.4 s | 22.2M |
| Position 3 | 6 | 11,030,083 | 0.7 s | 15.2M |
| Position 4 | 6 | 706,045,033 | 46.4 s | 15.2M |
| Position 5 | 5 | 89,941,194 | 4.7 s | 19.2M |

Kiwipete (position 2) at depth 6 also matches its 8,031,647,685 nodes.

**Search.** With 10 minutes on the clock the engine gives itself 15 seconds for the move. These are the deepest iterations it completed in that time, with quiescence nodes counted.

| Position | Depth reached | Time | Nodes | Nodes/sec |
|---|---|---|---|---|
| Starting position | 8 | 7.1 s | 9.9M | 1.4M |
| Kiwipete (middlegame) | 8 | 8.9 s | 13.7M | 1.5M |
| Position 3 (rook endgame) | 12 | 12.6 s | 24.1M | 1.9M |

## Playing on Lichess

The bot ran on a Raspberry Pi through [lichess-bot](https://github.com/lichess-bot-devs/lichess-bot), using the settings in `lichess_bot_config.yml`. `DeployBot` pulls the latest code, rebuilds the engine and restarts lichess-bot with it, and `monitor_bot.sh` restarts the bot if it stops.

## Next steps

- Bitboard board representation for faster move generation
- Better endgame and king safety evaluation
- Better clock management

## Acknowledgments

- [Chess Programming Wiki](https://www.chessprogramming.org/Main_Page)
- [Sebastian Lague's chess programming videos](https://www.youtube.com/watch?v=U4ogK0MIzqk)
- [lichess-bot](https://github.com/lichess-bot-devs/lichess-bot)

## License

MIT. See [LICENSE.md](LICENSE.md).
