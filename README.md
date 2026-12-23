# Block Ten Analyzer

This project uses a Monte Carlo simulation in C to analyze how often players win Block Ten, a solitaire card game. The simulator won **36,420 of 1,000,000 deals (3.642%)**. Almost twice as many deals ended before the first move.

## Rules and scoring

Deal nine cards face up from a standard 52-card deck. Remove two cards that add up to ten (aces count as one), or two face cards of the same rank. Refill empty spaces from the deck. Tens stay on the table and block spaces.

Each pair removed scores one point. A win is **24 pairs** with only the four tens left. If all nine spaces are occupied and no pair is available, the game ends. For example, four aces, four twos and a ten score zero even if the next card in the deck is a nine.

## Results

The [main implementation](src/main.c) at commit `5bb364d` ran with seed `1234505128374` and 16 POSIX threads. Each worker shuffled and scored 62,500 decks.

| Outcome | Games | Share |
| --- | ---: | ---: |
| No legal opening move | 66,305 | 6.6305% |
| At least one pair removed, then blocked | 897,275 | 89.7275% |
| Won | 36,420 | 3.6420% |

The simulator removed an average of 6.002 pairs per game. In an independent study of one million deals, Jan Wolter reported a 3.67% win rate and a 6.65% chance of no opening move. His ten-slot variant won 13.77% of deals, which illustrates how much a single extra space changes the game.

## Build and run

On Linux or WSL, you’ll need Git, GCC and Make. On Ubuntu or Debian, install them with `sudo apt install git build-essential`.

```sh
git clone https://github.com/ba2hankaya/BlockTenAnalyzer.git
cd BlockTenAnalyzer
```

The simulator runs 100 million games by default. To reproduce the results above, open [include/config.h](include/config.h) and change the `NUM_SIMS` line to `#define NUM_SIMS 1000000`. Leave the seed and thread count unchanged.

Build and run from the project folder.

```sh
make -C src
./src/simulator.exe
```

The simulator prints the scores and saves them in `output.json`. Look for `"24": 36420`. That means 36,420 games ended with all 24 pairs removed, for a win rate of 3.642%.

Scores 20 through 23 have zero counts. Once you remove 20 pairs, only four pairs and four tens remain. Even with all four tens on the table, you can expose at most four more cards without a match. A ninth card must make a pair, so you can always finish.

## How it works

Each worker uses a Fisher–Yates shuffle and tracks unmatched cards by rank. A new card either removes its matching rank or takes up a space. Since each rank has only one possible partner rank, the simulator can remove matches as it deals. It stops as soon as nine unmatched cards fill the table.

Workers keep separate score histograms. The main thread joins the workers, adds their counts and writes the result. The [random number generator](src/rng.c) uses SplitMix64 to initialize a separate xoshiro256++ state for each worker.

## Other implementations

| Branch | What changes |
| --- | --- |
| [nibble-packed-version](https://github.com/ba2hankaya/BlockTenAnalyzer/tree/nibble-packed-version) | Stores two ranks per byte and swaps individual four-bit values during the shuffle. A deck occupies 26 bytes. |
| [nibble-packed-version-single-threaded](https://github.com/ba2hankaya/BlockTenAnalyzer/tree/nibble-packed-version-single-threaded) | Runs the packed deck simulation on a single thread. |
| [bare-metal-version](https://github.com/ba2hankaya/BlockTenAnalyzer/tree/bare-metal-version) | Runs on the RISC-V QEMU `virt` machine. A linker script lays out memory, assembly sets up the stack and C writes results to the serial port. |

The Linux build steps also work on the two packed branches. The bare-metal branch requires a RISC-V cross-compiler and QEMU.
