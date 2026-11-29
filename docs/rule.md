# Impostr: Game Rules (v1)

## 0. Terms

- **Turn:** one player says one clue word.
- **Round:** one full cycle of clue turns, discussion, voting, and a possible elimination.
- **Starting player:** the player chosen at random at the start of the game, who begins the clue phase of every round.
- **Remaining player:** a player who has not been eliminated.
- **Stalled round:** a round that ends with nobody eliminated.
- **Modes:** Pass-the-phone (one device), Nearby (several devices, local network), Online (several devices, internet).

## 1. Players and Roles

- **R1.** A game has 3 to 12 players (both inclusive).
- **R2.** Each player is either an **Innocent** or an **Impostor**. Roles are assigned randomly.
- **R3.** The number of impostors is set at the start of the game. It must be strictly less than half of the players: 3-4 players allow 1, 5-6 allow 2, 7-8 allow 3, 9-10 allow 4, 11-12 allow 5.
- **R4.** All innocents receive the secret word.
- **R5.** Impostors do not receive the word. Each impostor receives a hint related to the word, plus a message that they are an impostor. Hints must not be too direct. Example: if the word is "vet", the hints could be "paws" or "net".
- **R6.** If there are 2 or more impostors, each impostor receives a different hint, and impostors are not told who the other impostors are.

## 2. Round Flow

- **R7.** After every player has seen their role, the game picks one random player as the starting player. In every round, the clue phase begins with the starting player, and turns go in a circle to the next remaining player. Example: with 6 players and player 4 as the starting player, the order is 4, 5, 6, 1, 2, 3, and then the clue phase ends. Eliminated players are skipped. If the starting player has been eliminated, the clue phase begins with the next remaining player after them in the circle.
- **R8.** On their turn, a player says one word related to the secret word. The time limit per turn is chosen at the start of the game: 30, 45, or 60 seconds.
- **R9.** After all turns, the players discuss who the impostor might be. The discussion time is chosen at the start of the game: 1, 2, 3, 4, or 5 minutes.
- **R10.** After the discussion, each remaining player votes for the player they think is an impostor.
- **R11.** In Nearby and Online modes, all players vote at the same time and have 30 seconds. In Pass-the-phone mode, players vote one at a time and each has 30 seconds. A player who does not vote in time has no vote counted.

## 3. Voting, Ties, and Stalled Rounds

- **R12.** A player may vote for any remaining player, including themselves. Each valid vote adds one to that player's count.
- **R13.** If one player has strictly more votes than everyone else, that player is eliminated.
- **R14.** If two or more players tie for the most votes, there is a **re-vote** in the same round. Only the tied players can be chosen. Every remaining player votes, including the tied players.
- **R15.** If the re-vote has one player with the most votes, that player is eliminated.
- **R16.** If the re-vote ties again, or if nobody votes in the re-vote, the round is stalled.
- **R17.** If nobody votes in the first vote, the round is stalled and there is no re-vote.
- **R18.** The game keeps a **stall counter**: the number of consecutive stalled rounds. It goes up by one for each stalled round. It resets to zero whenever any player is eliminated, including a random elimination.
- **R19.** After the first stalled round, nobody is eliminated and the next round begins.
- **R20.** If the stall counter reaches 2, the game eliminates a player at random at the end of that round:
  - If the round stalled because of a tied re-vote, the player is chosen from the players tied for the most votes in that re-vote. They do not have to be the same players as in the previous stalled round.
  - If the round stalled because nobody voted, the player is chosen from all remaining players.

## 4. Elimination and the Final Guess

- **R21.** When a player is eliminated (by vote or at random), their role is revealed to everyone.
- **R22.** If the eliminated player is an impostor, they have 30 seconds to guess the secret word.
- **R23.** If the guess is wrong or time runs out, the word stays hidden and the game continues, unless a win condition below is met.
- **R24.** If the eliminated player is an innocent, no guess happens.

## 5. Win Conditions

After each elimination, the game checks these in this order and stops at the first one that applies:

1. **Correct guess.** If an eliminated impostor guessed the word correctly, the impostors win. The winners are that impostor and every impostor who has not been eliminated.
2. **All impostors eliminated.** If no impostors remain (and the last one did not guess correctly), the innocents win.
3. **Impostors outnumber or equal innocents.** If the number of remaining innocents is less than or equal to the number of remaining impostors, the impostors win. The winners are the impostors who have not been eliminated. Impostors eliminated earlier do not win.
4. **Otherwise** the game continues with the next round.

## 6. Open Questions

- How is a typed guess matched against the secret word? (case, extra spaces, spelling mistakes)
- In Online mode, are clues spoken aloud or typed into the app?
- What happens when a turn timer runs out before a player says their clue?
- What happens when a player disconnects during an Online or Nearby game?
- How many hints does each word need? A 12-player game can have 5 impostors, so each word may need at least 5 different hints in the word packs.
- How are secret words and hints chosen, and should a recently used word be avoided?