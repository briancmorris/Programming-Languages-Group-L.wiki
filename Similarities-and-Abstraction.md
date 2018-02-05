## Similarities

* Use full **DECK** of regular playing **CARDS**
* **PLAYERS** take **TURNS**
* Each **PLAYER** has a **HAND** of **CARDS**
* Set win conditions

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
  -  Knows next player (or number, to indicate play direction)
  -  Score (rounds won-bartok, money/chips-blackjack)

State Machine (Turns)
  -  Players take turns.  Easy to implement an FSM here.

## Specifics for Blackjack:
Betting/Chips
  -  Blackjack will need some sort of betting implementation.  Could be abstracted to score keeping of some sort.
  -  Some games have "special" players (like the dealer in blackjack).  Perhaps Dealer is a SubClass of Player?
  -  Need a betting state in the state machine.

## Specifics for Bartok:
- Skipping a player
- Discarding multiple cards at a time
- Shuffling discarded cards into draw pile once it runs out (leave top discarded card to allow play to continue)