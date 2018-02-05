## Similarities

* Use full deck of regular playing cards
* u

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