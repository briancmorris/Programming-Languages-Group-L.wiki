## Similarities
* Use a common **GAME** space to maintain players and decks
* Use full **DECK** of regular playing **CARDS**
* **PLAYERS** take **TURNS**
* Each **PLAYER** has a **HAND** of **CARDS**
* Set win conditions

## Differences

* In Blackjack, the player accumulates points by drawing cards and in Bartok, the player gets points by discarding cards.
* The role of the dealer in Bartok is that of a normal player, but in Blackjack they have special mechanics for dealing cards to players and counting their score.
* In Bartok a player can interfere with another player's turn, while in Blackjack they cannot.
* Blackjack involves betting but Bartok doesn't.
* In Bartok there is a defined winner of the game, but in Blackjack the definition can vary (breaking even/earning additional money, being the highest earning player).

## Abstractions

Card Class
  -  Knows attribute
  -  Knows Card ID (perhaps?  Might be useful to have each card have a unique ID)
  -  Knows rank (number value)
  -  Knows owner (Probably Deck or Player)
  -  Face Up / Face Down
  -  Method for flip face up/down

Deck Class
  -  List of Cards
  -  Knows size
  -  Knows top card and contents
  -  Need methods for shuffling, dealing, add (discard), remove (draw from top), etc.

Hand Class
  -  List of Cards for a Player.
  -  Knows size
  -  Knows contents
  -  Knows owner (Player)
  -  Methods for draw and discard

Player Class
  -  Knows name
  -  Knows Hand
  -  Score (rounds won-bartok, money/chips-blackjack)

Game Class
  -  Knows players
  -  Knows player order (turns)
  -  Knows decks (draw/discard piles)
  -  Knows round number
  -  Knows win conditions
  -  Knows penalties/specific rules

State Machine (Turns)
  -  Players take turns.  Easy to implement an FSM here.

## Specifics for Blackjack:
Betting/Chips
  -  Blackjack will need some sort of betting implementation.  Could be abstracted to score keeping of some sort.
  -  Some games have "special" players (like the dealer in blackjack).  Perhaps Dealer is a SubClass of Player?
  -  Need a betting state in the state machine.

## Specifics for Bartok:
- Mechanics to skip a player's turn.
- The ability to discard multiple cards at a time.
- Re-shuffling discarded cards into the draw pile once the draw pile is empty (leave the top discarded card to allow play to continue).