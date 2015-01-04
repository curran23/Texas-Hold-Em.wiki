As of today, I have completed the coding and testing of the following methods

* Pair
* Three of a Kind
* Four of a Kind
* Two Pair

The next methods to be completed include 
* Full house
* Flush
* Straight
* Straight Flush (Royal Flush included)
* Hi-Card

As I am working through implementing these methods, I realized I could have saved a lot of code if I would have made separate methods to check for pairs in the players hand and on the board and made a method for three of a kind on the board alone. Most of the other possible hands in the game include either a pair or three of a kind in some way, and this will be one large portion of the refactoring process. Full house, for example, is just a pair and a three of a kind, so if had methods to check for three of a kind on the board and a pair in the players hand, I could use those methods to my advantage to reduce the amount of code I would need to write to check for all of these other possible hands.

