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

Deck Class
  -  List of Cards.
  -  Knows size
  -  Need methods for shuffling, dealing, etc.

Hand Class
  -  List of Cards for a player.
  -  Knows size
  -  Knows contents
  -  Knows owner

Player Class
  -  Knows name
  -  Knows hand
  -  Knows bets and money on hand (abstracted to score?)
  -  Some games have "special" players (like the dealer in blackjack).  Perhaps Dealer is a SubClass of Player?

State Machine (Turns)
  -  Players take turns.  Easy to implement an FSM here.

Betting/Chips
  -  Blackjack will need some sort of betting implementation.  Could be abstracted to score keeping of some sort.