As of today, I have completed the coding and testing of the following methods

* Pair
* Three of a Kind
* Four of a Kind
* Two Pair
* Flush

The next methods to be completed include 
* Full house
* Straight
* Straight Flush (Royal Flush included)
* Hi-Card

I ran into a problem today when trying to implement the straight hand evaluation. There needs to be some way to compare the ranks of the cards against one another. Currently the card ranks and suits are just strings, but I think I need to define a new type to be able to compare them to one another. I ran into this problem when trying to evaluate a straight because I didn't have an adequate way to evaluate the face cards. This will be my focus for the next few days as it will be more efficient to update all the hand evaluation methods to compare based on the value of the card, rather than just the string representation.

As I am working through implementing these methods, I realized I could have saved a lot of code if I would have made separate methods to check for pairs in the players hand and on the board and made a method for three of a kind on the board alone. Most of the other possible hands in the game include either a pair or three of a kind in some way, and this will be one large portion of the refactoring process. Full house, for example, is just a pair and a three of a kind, so if had methods to check for three of a kind on the board and a pair in the players hand, I could use those methods to my advantage to reduce the amount of code I would need to write to check for all of these other possible hands.

