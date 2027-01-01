# A Cooler, More Interesting Tic-Tac-Toe - Exploration

*I tried to open the earlier snake-variant and card-game explorations, but the reads failed, so this doesn't build on them. I've assumed you want something playable by two people, on screen and ideally on paper too.*

## Core Insight Deconstruction

Tic-tac-toe has great bones: you learn it in seconds, read the board at a glance and finish quickly. It's dull because of four separate things:

| Problem | Why it's boring | Possible fix |
|---|---|---|
| Solved | Good players always draw | Hidden information, bigger decision space |
| Board only fills up | Options shrink every turn | Removal, movement |
| Threats are obvious | Blocking is automatic | Delayed effects, double meanings |
| Every game is alike | No surprises or stories | Changing rules or goals |

**The design test:** add *one* rule, explainable in a sentence, that fixes at least two of these.

The obvious twists are taken. I found a Chrome extension that already [bundles Ultimate, 3-piece Infinite, Gobblet and Reverse versions](https://chromewebstore.google.com/detail/tic-tac-toe-2-%E2%80%93-offline-g/jebbnlmcgkjnhappeoogamioendaiffm). Someone has even layered quantum moves onto the nine-board Ultimate format. "Cooler" probably has to come from feel and social tension as much as from depth.

## Directions to Explore

### Direction 1: Collision
- **Description:** Both players secretly pick a square, then reveal together. If they pick the same one, it becomes a permanent wall. If both complete a line at once, play on.
- **Why it could work:** It turns calculation into mind-reading. "I knew you'd block there" is a fun moment.
- **Risks:** It may feel random, and walls could cause many draws.
- **First step:** Play 20 rounds on paper, writing moves on hidden slips.

### Direction 2: Ghosts
- **Description:** Each player keeps three marks. The oldest turns into a ghost that blocks its square for one turn, then vanishes.
- **Why it could work:** You have to plan around the future board.
- **Risks:** Vanishing marks are already common, so the ghost must change play enough to matter. Games could loop.
- **First step:** Play it with coins, flipping a coin to mark a ghost.

### Direction 3: Wraparound
- **Description:** Lines continue off one edge and onto the other, like Pac-Man.
- **Why it could work:** There are 12 winning lines instead of 8, and familiar instincts fail.
- **Risks:** On its own it's broken: draws are impossible and the first player can force a win.
- **First step:** Combine it with Collision, which removes the first-player advantage.

### Direction 4: Bid for the Turn
- **Description:** Each player starts with 10 chips. Both bid secretly, the winner pays the loser and places a mark. Ties alternate.
- **Why it could work:** Every move involves bluffing and economy, with no dice.
- **Risks:** It's slower. Bidding variants have been studied mathematically, so it isn't new.
- **First step:** Try it at a table with two piles of coins.

### Direction 5: Secret Shapes
- **Description:** Each player draws a hidden target, such as an L, three corners or a line. You win by forming yours.
- **Why it could work:** It adds deduction, since blocking requires guessing what your opponent wants.
- **Risks:** Shapes differ in difficulty. Digital play or cards are needed to keep them honest.
- **First step:** List 8 shapes and count how many placements each has on 3×3 or 4×4.

### Direction 6: Loser Writes the Law
- **Description:** Play a series. After each game the loser adds a rule from a deck ("center is lava", "marks slide down"). Rules stack.
- **Why it could work:** It creates stories, helps the weaker player and never plays the same way twice.
- **Risks:** Rules may contradict each other or make digital development balloon.
- **First step:** Write 15 rules on index cards and see which get laughs.

### Direction 7: Tilt
- **Description:** On your turn, either place a mark or rotate the board 90°, after which marks fall with gravity.
- **Why it could work:** It's very satisfying to watch, and one move can change every line.
- **Risks:** It's hard to visualize, so it may feel chaotic. Simultaneous wins need a ruling.
- **First step:** Build a clickable prototype with a falling animation.

### Direction 8: Roguelike Battler
- **Description:** Lines deal damage, and you collect special marks between fights.
- **Why it could work:** It gives solo players progression.
- **Risks:** This space is getting busy. [Tic Tactic](https://www.indie.io/news/tic-tactic-launches-today-on-steam/) has been on Steam since September 2025, and [Tic Card Toe](https://store.steampowered.com/app/4031860) is slated for Q2 2027. I also found [Twist-tac-toe](https://store.steampowered.com/app/3561860/Twisttactoe/) and [Tic Tac Rogue](https://steamstatistics.com/games/tic-tac-rogue).
- **First step:** Play those before designing anything. I'd skip this one unless you have a distinctive theme.

## Unexpected Connections

- **Rock-paper-scissors:** Collision is roughly its mind games with a board that remembers.
- **The number 15:** Taking turns picking numbers 1-9, aiming for three that sum to 15, [is secretly tic-tac-toe](https://sites.google.com/view/ultimate-tic-tac-toe/variations). You could disguise the board as cards, ingredients or musical notes.
- **Music:** Each square plays a note and fading marks form a loop, so a game leaves behind a tune.
- **Daily puzzle:** "Ghosts: win in 3", one shared position per day with a shareable result.
- **Combination to try:** Collision + Wraparound + Ghosts. It's potentially great, but probably one rule too many. Add them one at a time.

## Questions Worth Answering

1. **Who is it for?** Kids, bar friends and strategy fans need different games.
2. **Paper or screen?** Tilt and music favor screens, while Collision and bidding work anywhere.
3. **Is luck-like tension welcome,** or should skill decide everything?
4. **Does a rematch happen unprompted?** This is the most useful playtest signal.
5. **Is the goal a weekend toy or a product?**

**My pick:** start with **Collision**. It's one sentence long, needs no code and addresses the solved, predictable feel directly. Add Wraparound if games draw too often. If you'd rather have a pure strategy game, try Ghosts and write a small solver to check for a forced win before polishing it.