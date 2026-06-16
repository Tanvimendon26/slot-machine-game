# Python Slot Machine 🎰

A simple command-line slot machine game written in Python.

This project allows players to deposit money, place bets on multiple lines, spin a slot machine, and win money based on matching symbols.

## Features

* Deposit money before playing
* Bet on 1–3 lines
* Set a custom bet amount per line
* Random slot machine spins
* Winning line detection
* Balance tracking
* Input validation

## How It Works

1. Deposit an initial balance.
2. Choose how many lines to bet on.
3. Enter your bet amount per line.
4. Spin the slot machine.
5. Matching symbols across a line result in a payout.
6. Continue playing until you quit.

## Symbol Information

### Symbol Frequency

| Symbol | Count |
| ------ | ----- |
| A      | 2     |
| B      | 4     |
| C      | 6     |
| D      | 8     |

### Symbol Values

| Symbol | Multiplier |
| ------ | ---------- |
| A      | 5x         |
| B      | 4x         |
| C      | 3x         |
| D      | 2x         |

Rarer symbols pay more when matched.

## Project Structure

```text
.
└── main.py
```

## Running the Game

### Requirements

* Python 3.x

### Run

```bash
python main.py
```

## Example

```text
What would you like to deposit? $100

Current balance is $100

Press enter to spin (q to quit).

Enter the number of lines to bet on (1-3)? 2

What would you like to bet on each line? $10

You are betting $10 on 2 lines. Total bet is $20

A | B | D
A | A | A
C | D | B

You won $50.
You won on lines: 2
```

## Concepts Used

* Functions
* Loops
* Dictionaries
* Lists
* Random module
* Input validation
* Basic game logic

## Future Improvements

* Add diagonal paylines
* Add jackpot rewards
* Improve slot machine visuals
* Save player balances
* Build a GUI version

## License

This project is available for educational purposes.
