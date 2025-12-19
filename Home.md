<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Casino Card Games - GitHub Wiki (made with AI, Thanks Claude.ai!)</h1>
<h2>Welcome to Casino Card Games</h2>
<p>A command-line casino simulation featuring Blackjack with persistent chip tracking. Built in Python with plans for future poker implementation.</p>
<hr>
<h2>Table of Contents</h2>
<ul>
<li><a href="#features">Features</a></li>
<li><a href="#installation">Installation</a></li>
<li><a href="#quick-start">Quick Start</a></li>
<li><a href="#how-to-play">How to Play</a></li>
<li><a href="#game-rules">Game Rules</a></li>
<li><a href="#technical-details">Technical Details</a></li>
<li><a href="#future-development">Future Development</a></li>
</ul>
<hr>
<h2>Features</h2>
<ul>
<li><strong>Blackjack gameplay</strong> with classic casino rules</li>
<li><strong>Persistent chip tracking</strong> across gaming sessions</li>
<li><strong>Dealer AI</strong> following Las Vegas convention (hits on 15)</li>
<li><strong>Automatic hand scoring</strong> with proper Ace handling (11 or 1)</li>
<li><strong>Safety features</strong> to prevent infinite loops</li>
<li><strong>Logging system</strong> for game events and debugging</li>
<li><strong>Fuzzy matching</strong> for command-line game selection</li>
</ul>
<hr>
<h2>Installation</h2>
<h3>Prerequisites</h3>
<ul>
<li>Python 3.x</li>
<li>pip package manager</li>
</ul>
<h3>Required Dependencies</h3>
<pre><code class="language-bash">pip install pandas thefuzz
</code></pre>
<h3>Setup</h3>
<ol>
<li>Clone the repository</li>
<li>Install dependencies</li>
<li>Run the game using the command below</li>
</ol>
<hr>
<h2>Quick Start</h2>
<p>Start a game of Blackjack:</p>
<pre><code class="language-bash">python CardLineInterface.py -g blackjack
</code></pre>
<p>Or simply:</p>
<pre><code class="language-bash">python CardLineInterface.py --game blackjack
</code></pre>
<hr>
<h2>How to Play</h2>
<h3>Starting Your First Game</h3>
<p>When you first run the game, it automatically creates a <code>bank.csv</code> file to track your chips. You start with 100 chips.</p>
<h3>During Gameplay</h3>
<ol>
<li>
<p><strong>Initial Deal</strong>: You and the dealer each receive 2 cards. One of the dealer's cards is hidden.</p>
</li>
<li>
<p><strong>Your Turn</strong>: Decide whether to "hit" (draw another card) or "stand" (keep your current hand)</p>
<ul>
<li>Type <code>y</code> to hit</li>
<li>Type <code>n</code> to stand</li>
</ul>
</li>
<li>
<p><strong>Dealer's Turn</strong>: The dealer plays automatically according to house rules</p>
</li>
<li>
<p><strong>Results</strong>: Winner is determined and chips are awarded/deducted</p>
</li>
<li>
<p><strong>Continue Playing</strong>: Choose whether to play another round</p>
</li>
</ol>
<h3>Betting</h3>
<p>Currently, each round has a fixed bet of 10 chips.</p>
<hr>
<h2>Game Rules</h2>
<h3>Blackjack Rules</h3>
<ul>
<li><strong>Objective</strong>: Get closer to 21 than the dealer without going over</li>
<li><strong>Card Values</strong>:
<ul>
<li>Number cards (2-9): Face value</li>
<li>Face cards (J, Q, K, T): 10 points</li>
<li>Aces: 11 points, or 1 point if 11 would cause a bust</li>
</ul>
</li>
</ul>
<h3>Dealer Rules</h3>
<ul>
<li>Dealer must hit on 15</li>
<li>Dealer hits while their score is less than the player's score (and ≤21)</li>
</ul>
<h3>Winning Conditions</h3>
<ul>
<li><strong>Player Wins</strong>:
<ul>
<li>Dealer busts (over 21) and player doesn't</li>
<li>Player's score is higher than dealer's (both ≤21)</li>
</ul>
</li>
<li><strong>Dealer Wins</strong>:
<ul>
<li>Player busts</li>
<li>Dealer's score is higher than player's (both ≤21)</li>
</ul>
</li>
<li><strong>Draw</strong>:
<ul>
<li>Both bust</li>
<li>Same score</li>
</ul>
</li>
</ul>
<hr>
<h2>Technical Details</h2>
<h3>Architecture</h3>
<p>The application consists of two main classes:</p>
<h4><code>bank</code> Class</h4>
<p>Manages persistent chip tracking across gaming sessions using CSV storage.</p>
<p><strong>Key Methods</strong>:</p>
<ul>
<li><code>start_game()</code>: Initializes or loads existing bank data</li>
<li><code>updatechipcount()</code>: Updates and saves chip counts after each round</li>
</ul>
<h4><code>blackjack</code> Class</h4>
<p>Handles all game logic and state management.</p>
<p><strong>Key Methods</strong>:</p>
<ul>
<li><code>game_state()</code>: Main game loop</li>
<li><code>deal_hand()</code>: Draws cards from the deck</li>
<li><code>score_hand()</code>: Calculates hand values with Ace logic</li>
<li><code>dealer_logic()</code>: Implements dealer AI strategy</li>
<li><code>header_print()</code>: Displays game header</li>
</ul>
<h3>Data Persistence</h3>
<p>Player chip counts are stored in <code>bank.csv</code> with the following structure:</p>

username | blackjack chip count | poker chip count
-- | -- | --
guest | 100 | 100


<h3>Logging</h3>
<p>Game events are logged to daily log files named <code>YYYY-MM-DD.log</code>, capturing:</p>
<ul>
<li>Game start events</li>
<li>Hand metadata (cards, scores)</li>
<li>Dealer decision points</li>
<li>Exception handling</li>
</ul>
<h3>Safety Features</h3>
<p>The code implements safety measures to prevent infinite loops:</p>
<ul>
<li>Maximum hand size limit (5 additional cards)</li>
<li>Finite iteration counters in all while loops</li>
<li>Following Rule 2 of "The Power of 10: Rules for Developing Safety-Critical Code"</li>
</ul>
<hr>
<h2>Future Development</h2>
<h3>Planned Features</h3>
<ul>
<li><strong>Multiple user profiles</strong>: Currently only supports 'guest' username</li>
<li><strong>Dynamic betting</strong>: Variable bet amounts and different table limits</li>
<li><strong>Poker implementation</strong>: Framework exists but not yet developed</li>
<li><strong>Enhanced dealer strategies</strong>: More sophisticated AI options</li>
<li><strong>Statistics tracking</strong>: Win/loss records, streak tracking</li>
</ul>
<h3>Contributing</h3>
<p>This project is under active development. The poker mode is currently under construction.</p>
<hr>
<h2>Command-Line Options</h2>
<pre><code class="language-bash">python CardLineInterface.py -g [game]
python CardLineInterface.py --game [game]
</code></pre>
<p><strong>Available games</strong>: <code>blackjack</code>, <code>poker</code> (coming soon)</p>
<p>The game selector uses fuzzy matching, so minor typos will be caught and suggestions provided.</p>
<hr>
<h2>Troubleshooting</h2>
<p><strong>Game crashes</strong>: Check the daily log file for error details</p>
<p><strong>Bank file issues</strong>: Delete <code>bank.csv</code> to reset your chip count to 100</p>
<p><strong>Display issues</strong>: The game uses terminal clearing commands that work on both Windows (<code>cls</code>) and Unix-based systems (<code>clear</code>)</p>
<hr>
<h2>License</h2>
<p><em>Add your license information here</em></p>
<h2>Contact</h2>
<p><em>Add your contact information here</em></p></body></html><!--EndFragment-->
</body>
</html># Casino Card Games - GitHub Wiki

## Welcome to Casino Card Games

A command-line casino simulation featuring Blackjack with persistent chip tracking. Built in Python with plans for future poker implementation.

---

## Table of Contents

- [[Features](#features)](#features)
- [[Installation](#installation)](#installation)
- [[Quick Start](#quick-start)](#quick-start)
- [[How to Play](#how-to-play)](#how-to-play)
- [[Game Rules](#game-rules)](#game-rules)
- [[Technical Details](#technical-details)](#technical-details)
- [[Future Development](#future-development)](#future-development)

---

## Features

- **Blackjack gameplay** with classic casino rules
- **Persistent chip tracking** across gaming sessions
- **Dealer AI** following Las Vegas convention (hits on 15)
- **Automatic hand scoring** with proper Ace handling (11 or 1)
- **Safety features** to prevent infinite loops
- **Logging system** for game events and debugging
- **Fuzzy matching** for command-line game selection

---

## Installation

### Prerequisites

- Python 3.x
- pip package manager

### Required Dependencies

```bash
pip install pandas thefuzz
```

### Setup

1. Clone the repository
2. Install dependencies
3. Run the game using the command below

---

## Quick Start

Start a game of Blackjack:

```bash
python CardLineInterface.py -g blackjack
```

Or simply:

```bash
python CardLineInterface.py --game blackjack
```

---

## How to Play

### Starting Your First Game

When you first run the game, it automatically creates a `bank.csv` file to track your chips. You start with 100 chips.

### During Gameplay

1. **Initial Deal**: You and the dealer each receive 2 cards. One of the dealer's cards is hidden.

2. **Your Turn**: Decide whether to "hit" (draw another card) or "stand" (keep your current hand)
   - Type `y` to hit
   - Type `n` to stand

3. **Dealer's Turn**: The dealer plays automatically according to house rules

4. **Results**: Winner is determined and chips are awarded/deducted

5. **Continue Playing**: Choose whether to play another round

### Betting

Currently, each round has a fixed bet of 10 chips.

---

## Game Rules

### Blackjack Rules

- **Objective**: Get closer to 21 than the dealer without going over
- **Card Values**:
  - Number cards (2-9): Face value
  - Face cards (J, Q, K, T): 10 points
  - Aces: 11 points, or 1 point if 11 would cause a bust

### Dealer Rules

- Dealer must hit on 15
- Dealer hits while their score is less than the player's score (and ≤21)

### Winning Conditions

- **Player Wins**: 
  - Dealer busts (over 21) and player doesn't
  - Player's score is higher than dealer's (both ≤21)
  
- **Dealer Wins**:
  - Player busts
  - Dealer's score is higher than player's (both ≤21)
  
- **Draw**:
  - Both bust
  - Same score

---

## Technical Details

### Architecture

The application consists of two main classes:

#### `bank` Class
Manages persistent chip tracking across gaming sessions using CSV storage.

**Key Methods**:
- `start_game()`: Initializes or loads existing bank data
- `updatechipcount()`: Updates and saves chip counts after each round

#### `blackjack` Class
Handles all game logic and state management.

**Key Methods**:
- `game_state()`: Main game loop
- `deal_hand()`: Draws cards from the deck
- `score_hand()`: Calculates hand values with Ace logic
- `dealer_logic()`: Implements dealer AI strategy
- `header_print()`: Displays game header

### Data Persistence

Player chip counts are stored in `bank.csv` with the following structure:

| username | blackjack chip count | poker chip count |
|----------|---------------------|------------------|
| guest    | 100                 | 100              |

### Logging

Game events are logged to daily log files named `YYYY-MM-DD.log`, capturing:
- Game start events
- Hand metadata (cards, scores)
- Dealer decision points
- Exception handling

### Safety Features

The code implements safety measures to prevent infinite loops:
- Maximum hand size limit (5 additional cards)
- Finite iteration counters in all while loops
- Following Rule 2 of "The Power of 10: Rules for Developing Safety-Critical Code"

---

## Future Development

### Planned Features

- **Multiple user profiles**: Currently only supports 'guest' username
- **Dynamic betting**: Variable bet amounts and different table limits
- **Poker implementation**: Framework exists but not yet developed
- **Enhanced dealer strategies**: More sophisticated AI options
- **Statistics tracking**: Win/loss records, streak tracking

### Contributing

This project is under active development. The poker mode is currently under construction.

---

## Command-Line Options

```bash
python CardLineInterface.py -g [game]
python CardLineInterface.py --game [game]
```

**Available games**: `blackjack`, `poker` (coming soon)

The game selector uses fuzzy matching, so minor typos will be caught and suggestions provided.

---

## Troubleshooting

**Game crashes**: Check the daily log file for error details

**Bank file issues**: Delete `bank.csv` to reset your chip count to 100

**Display issues**: The game uses terminal clearing commands that work on both Windows (`cls`) and Unix-based systems (`clear`)

---

