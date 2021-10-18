# Acceptance Tests

## Use Case #1: Initial Game Setup
### Example #1
#### GIVEN:
Initiator wants to start a game.
#### WHEN:
Initiator chooses number of players.
##### AND
Each player draws a tile to decide starting player.
#### AND 
Each player draws 6 tiles to put in hand.
#### THEN:
Bank distributes starting cash.
##### AND
System decides which player starts.
##### AND
System puts drawn tiles into player hand.

## Use Case #2: Draw Tile
#### GIVEN:
Player has >6 tiles in their hand.
#### WHEN:
Player requests to draw a new tile.
#### THEN:
System distributes a tile.

## Use Case #3: Play Tile
### Example #1
#### GIVEN:
Chosen tile is valid.
#### WHEN:
Player choose tile to play.
#### THEN:
System puts tile on board
##### AND
System checks if new chain is started.
##### AND
System checks if merge is needed.

## Use Case #4: Found Corporation
### A player can found a corporation
#### GIVEN:
Player has a tile to place.
#### WHEN:
The Player places a tile connecting two or more other tiles.
#### THEN:
The Player chooses from among unselected corporations to place atop
one of the tiles they just connected, forming that corporation.

## Use Case #5: Merge Chain
### A player has triggered a merge
#### GIVEN:
The Player has a tile to place.
#### WHEN:
They place a legal tile between two or more non-safe corporations.
#### THEN:
The corporation(s) with fewer tiles become merged with the larger 
connecting corporation.

## Use Case #6: Merger Stock Disposal
### A player has defunct stocks to trade
#### GIVEN:
They have defunct stocks they want to exchange.
#### WHEN:
A merge has just occurred.
#### THEN:
In order of the merge-maker then moving clock-wise,
each play may trade any number of sets of two defunct stocks into 
the bank and receive one stock of the newly merged corporation.

## Use Case #7: Buy Stock
### Example #1
#### GIVEN:
After player has played a tile.
#### WHEN:
Player picks stock to buy.
#### AND:
System checks if stock is available.
#### AND: 
System determines price of stock.
#### AND:
Player picks 3 or less stocks to buy.
#### BUT:
If player doesn't have the money to buy stocks return nothing.
#### THEN: 
Player receives the purchased stocks.

## Use Case #8: Sell Stock
### Example #1
#### GIVEN:
Once a corporation merger has started.
#### WHEN:
Player picks stock and the number of stocks to sell.
#### AND: 
System determines price of the stock.
#### THEN:
Player receives money based on the sell price and number of stocks sold.

## Use Case #9: Unplayable Tile
### Example #1
#### GIVEN:
At the end of a player's turn.
#### WHEN:
Player checks for any permanently unplayable tiles.
#### AND:
The player then may discard the unplayable tiles.
#### THEN:
Player draws an amount of tiles equal to how many they discarded.

