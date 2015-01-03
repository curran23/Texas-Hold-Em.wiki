Betting is obviously an important part of many card games, especially poker. At this time, I do not have a betting system set up or even planned out. I have thought about how I would go about it, and I think most ideas or possibilities are quite similar and will work just fine. My current thought would be a simple system where each player is allocated the same amount at the beginning of the game, and they are allowed to choose bets that are either pre selected or they could provide their own bet amount. The bets would then be stored in a pot, which would then be allocated to the winner(s) at the end of the hand. The only issues I currently see are the issue of side pots based on someone going all in. I am not sure how to handle this, it might require some sort of array that has the possible winners and picks the best hand out of only those players.

Some of the main considerations I need to take into account when planning the betting system include 
* Creating a 'Player' object that has a hand and a chip balance
* The ante of the hand/round
* Pots and side pots
* Allocating pots and side pots to the correct players
* Removing the players bet amount from their balance and ensuring they don't bet more than they currently have