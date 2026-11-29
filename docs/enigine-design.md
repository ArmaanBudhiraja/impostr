# Impostr — Engine Design

**Document:** `engine-design.md`  
**Version:** 1.2  
**Status:** Draft

---

## 1. Purpose

This document defines how Impostr's game engine manages gameplay, player actions, voting, eliminations, and win conditions.

The engine must follow the rules defined in `rules.md` and behave consistently across all game modes:

- **Pass-the-phone:** Multiple players share one device.
- **Nearby:** Each player uses their own device while playing locally.
- **Online:** Players connect through private rooms or public matchmaking.

The engine is responsible for game logic, not screen layouts, networking, or timer scheduling.

## 2. Core Design Principles

1. **Single source of truth:** The engine owns the authoritative game state.
2. **Rule consistency:** All game modes follow the same gameplay rules.
3. **Separation of concerns:** UI, networking, timers, and game logic remain separate.
4. **Predictable transitions:** Every phase change follows a defined transition.
5. **Player privacy:** Players receive only information they are allowed to see.
6. **Validation:** Every incoming action is validated before changing the state.
7. **Testability:** Game logic can be tested without running the UI, network, or real timers.
8. **Deterministic processing:** Given the same state and input, the engine produces the same result, except where randomness is explicitly supplied or controlled.

## 3. Engine Responsibilities

The engine is responsible for:

- Creating and initializing games.
- Assigning roles and secret information.
- Selecting the starting player.
- Managing clue turns and round order.
- Managing discussion and voting phases.
- Counting votes and resolving ties.
- Tracking consecutive stalled rounds.
- Processing random eliminations.
- Processing player eliminations.
- Handling the impostor's final guess.
- Checking win conditions.
- Determining the winner or winners.
- Producing events describing state changes.
- Providing player-specific views of the game state.

The engine does not:

- Render screens or animations.
- Manage network connections.
- Schedule or read timers.
- Decide which game mode is being played.
- Deliver events to clients.

## 4. Game State

The game state represents the authoritative information about a match.

### 4.1 Game State Structure

Conceptually:

```text
GameState
├── gameId
├── status
├── currentPhase
├── players[]
├── originalPlayerOrder[]
├── roundNumber
├── startingPlayerId
├── roundTurnOrder[]
├── currentTurnIndex
├── secretWord
├── impostorHints
├── gameSettings
├── votingState
├── stallCounter
├── eliminationHistory[]
├── winners[]
└── timestamps
```

This is a conceptual structure, not a final programming-language implementation.

`currentPlayerId` is not stored separately. It is derived from `roundTurnOrder[]` and `currentTurnIndex`.

### 4.2 Player Structure

Conceptually:

```text
Player
├── playerId
├── displayName
├── role
├── hint
├── status
├── clueHistory[]
└── connectionStatus
```

Possible player statuses:

- `ACTIVE`
- `ELIMINATED`

**Important:** `status` is the single source of truth for whether a player is eliminated.

Do not separately maintain an `isEliminated` boolean or an independent `eliminatedPlayers[]` list.

Remaining-player and eliminated-player lists are derived from `players[]` using each player's status.

Votes are not stored in each player's `voteHistory`. They are stored centrally in `votingState`.

### 4.3 Player Roles

Possible roles:

- `INNOCENT`
- `IMPOSTOR`

Innocents receive the secret word.

Impostors receive individual related hints and do not know the identities of other impostors.

The engine must keep role and secret information private from players who should not know it.

### 4.4 Player Order

Maintain two separate concepts:

**`originalPlayerOrder[]`**

- Created when the game starts.
- Contains the original circular player order.
- Never changes during the match.
- Used to determine turn order after eliminations.

**`roundTurnOrder[]`**

- Generated at the beginning of each round.
- Contains only currently active players.
- Starts with the appropriate player based on the original circular order.
- Used for clue turns in that round.

If the starting player has been eliminated, the round begins with the next active player after them in the original circular order.

Eliminated players are skipped.

`currentPlayerId` is derived using the current turn index. It is not stored as a second source of truth.

### 4.5 Voting State

Conceptually:

```text
VotingState
├── votes[]
├── initialTiedPlayerIds[]
└── revoteTiedPlayerIds[]
```

Each vote records information such as:

```text
Vote
├── voterId
├── targetPlayerId
└── votingStage
```

`votingStage` distinguishes between the initial vote and the re-vote.

The engine derives vote counts, highest vote totals, and ties from `votes[]`. It does not store separate vote tallies.

The tie fields have distinct purposes:

- `initialTiedPlayerIds[]`: Players tied for the highest number of votes in the initial vote. These are the only eligible targets in the re-vote.
- `revoteTiedPlayerIds[]`: Players tied for the highest number of votes in the re-vote itself.

The re-vote candidates are derived from `initialTiedPlayerIds[]`. They do not need another stored field.

**Important:** Random elimination after a second consecutive stalled round caused by a tied re-vote must use `revoteTiedPlayerIds[]`, not `initialTiedPlayerIds[]`.

For example, if A, B, and C tie in the initial vote, but only B and C tie in the re-vote, the random elimination pool is B and C.

### 4.6 Game Settings

Game settings include:

- Total player count.
- Chosen impostor count.
- Clue turn time limit.
- Discussion duration.
- Other configurable match settings.

The game mode is not part of the engine state. It is handled by the surrounding application layer.

## 5. Game Phases and Transitions

### 5.1 Defined Game Phases

A phase represents a point where the game is waiting for an external input or is in a terminal state.

| Phase | Purpose |
|---|---|
| `LOBBY` | Players join and wait for the game to start. |
| `ROLE_DISTRIBUTION` | Players privately view their assigned roles and information. |
| `CLUE_PHASE` | Active players give their clues in order. |
| `DISCUSSION_PHASE` | Players discuss and decide whom to vote for. |
| `VOTING_PHASE` | Players submit their initial votes. |
| `REVOTE_PHASE` | Players vote again when the initial vote produces a tie. |
| `ELIMINATION_PHASE` | The selected player is eliminated, their role is revealed, and the game waits for the reveal to be acknowledged. |
| `FINAL_GUESS_PHASE` | An eliminated impostor gets an opportunity to guess the secret word. |
| `GAME_OVER` | The match has ended and the winners are determined. |

The following are internal operations, not phases:

- Starting-player selection.
- Preparing the next round.
- Counting votes.
- Resolving stalled rounds.
- Random elimination.
- Checking win conditions.

These operations do not wait for player input.

### 5.2 One Source of Truth for Game Flow

The transition table in Section 5.4 is the authoritative description of game flow.

There is no separate flow diagram. This avoids maintaining two descriptions that could contradict each other.

### 5.3 Internal Processing

Some game operations happen immediately after an input is accepted.

**Starting a round:**

1. Determine the first active player using the original player order and the starting-player rules.
2. Generate `roundTurnOrder[]`.
3. Set `currentTurnIndex` to the first player.
4. Enter `CLUE_PHASE`.

**Resolving a vote:**

1. Derive vote counts from the recorded votes.
2. Determine whether there is a unique highest vote, a tie, or no votes.
3. If required, update the stall counter.
4. If the second consecutive stall triggers random elimination, select from the correct random pool.
5. Determine the next phase.

**Processing an elimination:**

1. Mark the selected player as eliminated.
2. Record the elimination.
3. Reset the stall counter.
4. Reveal the player's role.
5. Wait for the reveal acknowledgement.
6. Continue to the final guess or process win conditions.

**Processing win conditions:**

Evaluate the conditions in the priority order defined in Section 14.

These are internal operations, not additional phases.

### 5.4 Phase Transition Table

This table is the single source of truth for phase transitions.

| Current phase | Condition or input | Next phase |
|---|---|---|
| `LOBBY` | Host starts the game | `ROLE_DISTRIBUTION` |
| `ROLE_DISTRIBUTION` | All players have viewed their roles; starting player is selected internally | `CLUE_PHASE` |
| `CLUE_PHASE` | All eligible players have completed their clue turns | `DISCUSSION_PHASE` |
| `DISCUSSION_PHASE` | Discussion is closed | `VOTING_PHASE` |
| `VOTING_PHASE` | One player has a unique highest vote count | `ELIMINATION_PHASE` |
| `VOTING_PHASE` | Multiple players tie for the highest vote count | `REVOTE_PHASE` |
| `VOTING_PHASE` | No votes; stall processing results in no elimination | `CLUE_PHASE` |
| `VOTING_PHASE` | No votes; second consecutive stall triggers random elimination | `ELIMINATION_PHASE` |
| `REVOTE_PHASE` | One eligible player has a unique highest vote count | `ELIMINATION_PHASE` |
| `REVOTE_PHASE` | Re-vote tie or no votes; stall processing results in no elimination | `CLUE_PHASE` |
| `REVOTE_PHASE` | Re-vote tie or no votes; second consecutive stall triggers random elimination | `ELIMINATION_PHASE` |
| `ELIMINATION_PHASE` | Reveal is acknowledged; eliminated player is an innocent; game continues | `CLUE_PHASE` |
| `ELIMINATION_PHASE` | Reveal is acknowledged; eliminated player is an innocent; a win condition is reached | `GAME_OVER` |
| `ELIMINATION_PHASE` | Reveal is acknowledged; eliminated player is an impostor | `FINAL_GUESS_PHASE` |
| `FINAL_GUESS_PHASE` | Guess is correct | `GAME_OVER` |
| `FINAL_GUESS_PHASE` | Guess is wrong or expires; game continues | `CLUE_PHASE` |
| `FINAL_GUESS_PHASE` | Guess is wrong or expires; a win condition is reached | `GAME_OVER` |

When entering `CLUE_PHASE` after an elimination or a stalled round, the engine prepares the next round internally. There is no separate round-transition phase.

### 5.5 Phase Invariants

The engine should enforce these conditions:

- Only active players can take part in clue turns.
- Only active players can vote.
- Only the current player can submit a clue during their turn.
- Only eligible re-vote candidates can receive votes during a re-vote.
- Only an eliminated impostor can submit a final guess.
- A player cannot submit multiple votes in the same voting stage.
- A phase cannot advance before its required conditions are satisfied.
- A reveal must be acknowledged before the game proceeds from `ELIMINATION_PHASE`.

## 6. Game Initialization

When a host starts a match:

1. Validate the player count: minimum 3, maximum 12.
2. Validate the chosen impostor count against the maximum allowed for that player count.
3. Create the game state.
4. Store the original player order.
5. Assign the chosen number of impostors.
6. Select a secret word and related impostor hints.
7. Initialize the round number and stall counter.
8. Set every player's status to `ACTIVE`.
9. Begin role distribution.

### 6.1 Maximum Impostor Count

The following table represents the **maximum** number of impostors, not a fixed count.

| Players | Maximum impostors |
|---:|---:|
| 3–4 | 1 |
| 5–6 | 2 |
| 7–8 | 3 |
| 9–10 | 4 |
| 11–12 | 5 |

The host chooses the impostor count, subject to this maximum.

The number of impostors must always remain strictly less than half the total number of players.

Roles are assigned according to the chosen impostor count.

## 7. Round Management

Each round consists of:

1. Clue phase.
2. Discussion phase.
3. Voting phase.
4. Optional re-vote.
5. Elimination processing, if applicable.
6. Win-condition processing.
7. Preparation of the next round, if the game continues.

The engine increments the round number when it prepares a new round.

## 8. Clue Phase

### 8.1 Turn Order

At the beginning of each round:

1. Determine the first active player using the original player order.
2. Generate `roundTurnOrder[]` containing only active players.
3. Set `currentTurnIndex` to the first player.
4. Wait for that player's clue turn to complete.

### 8.2 Clue Submission

Each active player gives one word related to the secret word.

The engine records a clue submission when the player completes their turn.

In Pass-the-phone mode, a player speaks their clue aloud and the app needs an explicit input to indicate that the turn is complete. The engine does not need to record or recognize spoken audio.

If typed clues are supported in a game mode, the player may submit the clue through the app.

### 8.3 Turn Completion

When a clue turn is completed:

1. Mark the player's turn as complete.
2. Advance `currentTurnIndex`.
3. Skip any players who are not active.
4. When all eligible players have completed their turns, enter the discussion phase.

### 8.4 Clue Timeout

The clue time limit can be configured as:

- 30 seconds
- 45 seconds
- 60 seconds

The consequence of a clue timeout remains an open rule decision.

The timer is managed outside the engine. The engine receives an input indicating that the current clue turn has expired.

## 9. Discussion Phase

After all clue turns are complete, the engine enters the discussion phase.

The discussion duration can be configured between 1 and 5 minutes.

The timer is managed outside the engine.

When the surrounding application layer closes the discussion, it sends a `DiscussionClosed` input and the engine enters the voting phase.

## 10. Voting

### 10.1 Initial Vote

Every active player gets an opportunity to vote.

Players may vote for any remaining player, including themselves.

Missing votes are not counted.

### 10.2 Voting Collection

The engine does not know which game mode is being used. It only receives valid vote submissions and a signal that voting is closed.

The surrounding application layer is responsible for collecting votes.

**Pass-the-phone:**

- Players vote one at a time on the shared device.
- Each voter gets 30 seconds.
- If a player submits a vote, the application advances to the next voter.
- If a player times out, the application records no vote for that player and advances to the next voter.
- Once every active player has had an opportunity to vote, the application sends `VotingClosed`.

**Nearby and Online:**

- Voting happens simultaneously.
- Every active player gets 30 seconds.
- When the shared timer expires, the application sends `VotingClosed`.
- Missing votes are excluded from the count.

The engine does not manage individual voter timers or the collective voting timer.

### 10.3 Vote Counting

When the engine receives `VotingClosed`:

- A unique highest vote count identifies the player to eliminate.
- A tie for the highest vote count triggers a re-vote.
- No votes trigger stalled-round processing.

Vote counts and ties are derived from the stored votes.

## 11. Re-vote

A re-vote happens only when the initial vote has a tie for the highest number of votes.

Rules:

1. Only players tied in the initial vote are eligible targets.
2. All currently active players may vote.
3. The same voting collection approach applies.
4. The surrounding application layer sends `VotingClosed` when the re-vote is complete.
5. A unique highest vote count results in elimination.
6. A tie or no votes results in a stalled round.

The re-vote tie must be recorded separately from the initial tie because it determines the random elimination pool if the second consecutive stall rule applies.

## 12. Stalled Rounds

A round is considered stalled when:

- The initial vote receives no votes, or
- The re-vote ends in a tie or receives no votes.

A stalled round does not immediately eliminate someone.

The engine maintains a consecutive stall counter:

- First consecutive stalled round: increment the counter and proceed to the next round without an elimination.
- Second consecutive stalled round: perform a random elimination according to the rules below.
- Any round that successfully eliminates a player resets the counter to zero.

### 12.1 Random Elimination Pool

| Reason for the second consecutive stall | Random elimination pool |
|---|---|
| Re-vote ends in a tie | Players tied for the highest votes in that re-vote (`revoteTiedPlayerIds[]`) |
| No one votes | All currently active players |

Random elimination is an internal operation. The engine selects one eligible player and proceeds to the normal elimination phase.

## 13. Elimination and Final Guess

### 13.1 Elimination

When a player is selected for elimination:

1. Change their status to `ELIMINATED`.
2. Record the elimination in the history.
3. Reset the consecutive stall counter.
4. Reveal their role.
5. Enter `ELIMINATION_PHASE` and wait for the reveal acknowledgement.

The eliminated player must no longer participate in future clue turns or votes.

### 13.2 Reveal Acknowledgement

The application sends `ContinueAfterReveal` when the reveal has been acknowledged.

This is an external input because the engine waits for the reveal to be shown and acknowledged.

After acknowledgement:

- If the eliminated player is an innocent, process win conditions.
- If the eliminated player is an impostor, enter the final guess phase.

### 13.3 Final Guess

When an impostor is eliminated, they receive 30 seconds to guess the secret word.

- Correct guess: impostors win.
- Wrong guess: process win conditions.
- Timeout: process win conditions.

The timer is managed outside the engine. The engine receives either a guess submission or a final-guess-expired input.

The exact rules for matching guesses (case sensitivity, spelling variations, and similar wording) remain an open rule decision.

## 14. Win Conditions

Win conditions must be checked in the following priority order.

### 14.1 Priority 1 — Correct Final Guess

If an eliminated impostor correctly guesses the secret word:

- Impostors win.
- The winner set includes that eliminated impostor and every impostor who has not yet been eliminated.

This condition takes priority over the other win conditions.

### 14.2 Priority 2 — No Impostors Remain

If no impostors remain and the final-guess condition did not produce an impostor victory:

- Innocents win.

### 14.3 Priority 3 — Impostors Equal or Outnumber Innocents

If the number of remaining impostors is greater than or equal to the number of remaining innocents:

- Impostors win.
- Only surviving impostors are included in the winner set.

### 14.4 Otherwise

If none of the above conditions is satisfied:

- The game continues.
- The engine prepares the next round internally and enters `CLUE_PHASE`.

## 15. Timers

Timers are managed outside the engine.

The surrounding application layer is responsible for:

- Starting timers.
- Tracking deadlines.
- Detecting expiration.
- Sending the appropriate input to the engine.
- Cancelling timers when a phase ends.

The engine never reads the system clock or schedules timers.

Relevant timeout-related inputs include:

- `ClueTurnExpired`
- `DiscussionClosed`
- `VotingClosed`
- `FinalGuessExpired`

This makes the engine easier to test because tests can send timeout inputs directly without waiting for real time to pass.

## 16. Events and State Updates

The engine does not deliver events or manage subscriptions.

Instead, each input is processed as a function that produces:

1. A new game state.
2. A list of events describing what happened.

Conceptually:

```text
processInput(currentState, input)
    -> updatedState, events[]
```

Examples of events:

- `PLAYER_JOINED`
- `GAME_STARTED`
- `ROLE_VIEWED`
- `STARTING_PLAYER_SELECTED`
- `CLUE_TURN_STARTED`
- `CLUE_TURN_COMPLETED`
- `DISCUSSION_STARTED`
- `VOTING_STARTED`
- `VOTE_SUBMITTED`
- `VOTING_COMPLETED`
- `REVOTE_STARTED`
- `PLAYER_ELIMINATED`
- `ROLE_REVEALED`
- `FINAL_GUESS_STARTED`
- `FINAL_GUESS_COMPLETED`
- `ROUND_STARTED`
- `GAME_OVER`

The UI and networking layers decide how to deliver and display these events.

The engine only describes what happened.

For an invalid input, the engine must reject it without corrupting the current state. The exact error representation can be decided during implementation.

## 17. Game Modes

The engine does not store or manage the game mode.

The surrounding application layer handles the differences between modes.

### 17.1 Pass-the-phone

- One device is shared by all players.
- Players privately view their roles one at a time.
- Clues are spoken aloud.
- Voting is sequential.
- The application manages individual voter timers.
- The application sends `VotingClosed` after every active player has had an opportunity to vote.

### 17.2 Nearby

- Each player uses their own device.
- Players participate in the same local match.
- Role information is shown privately on each device.
- Voting is simultaneous.
- The application manages the shared voting timer and sends `VotingClosed` when it expires.

### 17.3 Online

- Players connect through private rooms or public matchmaking.
- The authoritative game state is controlled by the trusted game service.
- Voting is simultaneous.
- The application manages the shared voting timer and sends `VotingClosed` when it expires.
- The full authoritative state never leaves the server.

All three modes use the same engine rules and state transitions.

## 18. Security and Player Visibility

The engine maintains the full authoritative game state.

A separate visibility function produces the information that a particular player is allowed to see.

Conceptually:

```text
getPlayerView(fullGameState, playerId)
    -> playerVisibleState
```

The function should ensure:

- Innocents can see their own role and secret word.
- Impostors can see their own role and individual hint.
- Impostors cannot see the identities of other impostors.
- Players cannot see another player's role before it is revealed.
- Eliminated players cannot submit new clues or votes.
- Players cannot submit actions on behalf of another player.

The full authoritative state must never be sent to an ordinary player client in Online mode.

The server uses `getPlayerView` to create the safe player-specific state before sending it to a client.

## 19. Error Handling and Validation

Every incoming input must be validated.

Examples:

- Reject actions submitted during the wrong phase.
- Reject actions from eliminated players.
- Reject duplicate votes.
- Reject votes for ineligible re-vote targets.
- Reject actions for turns that have already completed.
- Reject final guesses from players who are not eligible.
- Prevent the same player from being eliminated more than once.
- Reject a reveal acknowledgement if no elimination reveal is pending.
- Reject a voting-closed input if voting is not currently active.

Invalid inputs must not corrupt or partially update the game state.

## 20. History and Logging

The engine should maintain a record of important match events.

This may include:

- Player joins.
- Role assignments.
- Clue submissions.
- Votes.
- Re-votes.
- Eliminations.
- Final guesses.
- Round starts.
- Match results.

The history can support debugging, match summaries, and future statistics.

Sensitive information should not be exposed to players through ordinary game history.

## 21. Engine Public Interface — Inputs

The engine's public interface consists of inputs that the surrounding application can send to it.

The engine validates each input and returns an updated state and a list of events.

| Input | Sent by | Valid phase | Purpose |
|---|---|---|---|
| `JoinGame` | Player/application | `LOBBY` | Add a player to the match. |
| `StartGame` | Host | `LOBBY` | Start the match using the selected settings. |
| `ViewRole` | Player | `ROLE_DISTRIBUTION` | Confirm that the player has viewed their role. |
| `EndClueTurn` | Current player/application | `CLUE_PHASE` | Mark the current player's spoken clue turn as complete. |
| `SubmitClue` | Current player | `CLUE_PHASE` | Submit a typed clue, if typed clues are supported. |
| `ClueTurnExpired` | Timer/application layer | `CLUE_PHASE` | Notify the engine that the current clue turn has expired. |
| `DiscussionClosed` | Timer/application layer | `DISCUSSION_PHASE` | Close discussion and begin voting. |
| `SubmitVote` | Active player | `VOTING_PHASE` or `REVOTE_PHASE` | Record a player's vote for the current voting stage. |
| `VotingClosed` | Application layer | `VOTING_PHASE` or `REVOTE_PHASE` | Indicate that all voters have had their opportunity or the collective voting period has ended. |
| `ContinueAfterReveal` | Host/device operator/application | `ELIMINATION_PHASE` | Acknowledge the elimination reveal and continue the game. |
| `SubmitGuess` | Eliminated impostor | `FINAL_GUESS_PHASE` | Submit the final secret-word guess. |
| `FinalGuessExpired` | Timer/application layer | `FINAL_GUESS_PHASE` | Notify the engine that the final guess time has expired. |

### 21.1 Input Rules

- Every input must be validated against the current phase.
- The engine must verify that the sender is eligible to perform the action.
- A player cannot submit an action after the relevant phase or turn has ended.
- The engine does not read the clock to determine whether an input is late. The surrounding layer handles deadlines and sends the appropriate input.
- The engine does not know whether voting is sequential or simultaneous.
- The application layer sends `VotingClosed` only after the voting method has finished collecting votes.
- A missing vote is represented by the absence of a vote submission. The engine does not need to store a special no-vote record.
- The engine does not accept a client-provided winner or elimination result. It calculates those outcomes itself.

### 21.2 Pass-the-phone Voting Timeout Example

Suppose five active players are voting:

1. P1 submits a vote.
2. P2's individual timer expires; the application records no vote for P2 and advances.
3. P3 submits a vote.
4. P4's individual timer expires; the application records no vote for P4 and advances.
5. P5 submits a vote.
6. The application sends `VotingClosed`.
7. The engine counts the three submitted votes. P2 and P4 are simply absent from the vote records.

The engine does not receive a separate timeout input for P2 or P4. It only receives the completed voting submissions and the final `VotingClosed` input.

## 22. Testing Requirements

The engine should be tested independently of the UI, networking, and real timers.

Important test cases include:

### Initialization

- Minimum player count.
- Maximum player count.
- Correct maximum impostor count for every player-count range.
- Valid host-selected impostor counts.
- Invalid impostor counts.
- All players initially active.

### Turn Order

- Correct circular order.
- Eliminated players skipped.
- Starting player eliminated between rounds.
- Correct next active player selected.
- Current player correctly derived from the turn order and index.

### Voting

- Unique highest vote count.
- Initial tie.
- Re-vote with a unique result.
- Re-vote tie.
- No votes in initial vote.
- No votes in re-vote.
- Self-voting.
- Missing votes.
- Duplicate vote rejection.
- Votes stored once and tallies derived correctly.

### Stalled Rounds

- First stalled round does not eliminate anyone.
- Second consecutive stalled round triggers random elimination.
- Successful elimination resets the stall counter.
- Re-vote tie pool uses the final re-vote tie, not the initial tie.
- No-vote random elimination uses all active players.

### Elimination and Final Guess

- Elimination updates player status.
- Reveal acknowledgement is required.
- Eliminated players cannot vote or give clues.
- Correct impostor guess.
- Incorrect impostor guess.
- Final guess expiration.

### Win Conditions

- Last impostor eliminated.
- Impostor correctly guesses the secret word.
- Impostors equal or outnumber innocents.
- Correct winner set for each condition.
- Correct priority when multiple conditions could appear relevant.

### Inputs and State Updates

- Valid input produces the expected updated state.
- Invalid input leaves the state unchanged.
- Events correctly describe state changes.
- Old or repeated inputs do not cause duplicate actions.
- Timer-related inputs can be tested without waiting for real time.

### Player Visibility

- Innocent receives only their permitted information.
- Impostor receives only their permitted information.
- Other players' roles remain hidden until revealed.
- Full state is not exposed through the player-specific view.

## 23. Open Questions

The following gameplay decisions remain unresolved:

1. **Guess matching:** Should guesses require exact spelling, or accept case-insensitive and common spelling variations?
2. **Online clues:** Should players speak clues, type them, or support both?
3. **Clue timeout:** What happens when a player does not give a clue before their timer expires?
4. **Disconnect handling:** What happens when a player disconnects during a match?
5. **Hint count:** How many related hints should each impostor receive?
6. **Word selection:** How should secret words and related hints be selected?
7. **Recent words:** How should the game avoid repeating recently used words?

The following architectural decisions are established for this version:

- Game mode stays outside the engine.
- Timers stay outside the engine.
- Each engine input returns an updated state and events.
- Events are delivered by the UI and networking layers.
- Player-specific visibility is produced through `getPlayerView`.
- The full authoritative state stays on the server in Online mode.

## 24. Implementation Guidelines

- Do not mix UI code with game rules.
- Do not duplicate information that can be derived from an existing source of truth.
- Store votes once and derive vote counts and ties.
- Do not store `currentPlayerId` separately from the turn order and index.
- Do not store game mode or timer state inside the engine.
- Do not let clients decide authoritative game outcomes in Online mode.
- Validate every input before applying it.
- Keep phase transitions consistent with Section 5.4.
- Keep instant internal processing separate from waiting phases.
- Return state updates and events rather than delivering events directly.
- Use player-specific state views to protect private information.
- Write tests for rules before relying on the UI to verify them.
- Avoid implementing unresolved gameplay questions without first agreeing on their behavior.

## 25. Related Documents

- `rules.md` — The authoritative source for gameplay rules.
- `engine-design.md` — Describes how those rules are represented and processed by the game engine.

**Source of truth:** If an implementation detail in this document conflicts with an explicit gameplay rule in `rules.md`, the gameplay rule takes priority. Update this design document to reflect the agreed rule before implementing the conflicting behavior.