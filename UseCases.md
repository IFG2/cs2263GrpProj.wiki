# Game setup

## Use Case #1: Initial Game Setup
| Actions performed by game initiator         | Actions performed by player         | Responses from system                                                                                                             |
|---------------------------------------------|-------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| 1. Game initiator starts game.              |                                     |                                                                                                                                   |
|                                             |                                     | 2. System asks number of players.                                                                                                 |
| 3. Game initiator inputs number of players. |                                     |                                                                                                                                   |
|                                             |                                     | 4. System instantiates number of players.                                                                                         |
|                                             |                                     | 5. Bank (system) gives starting cash to each player.                                                                              |
|                                             |                                     | 6. System outputs message about deciding which player starts. System prompts each player to choose a tile.                        |
|                                             | 7. Each player draws a tile.        |                                                                                                                                   |
|                                             |                                     | 8. System places tiles on board. Player whose tile is closest to A1 will start. System outputs message about which player starts. |
|                                             |                                     | 9. System instructs players to each draw 6 more tiles.                                                                            |
|                                             | 10. Each player draws 6 more tiles. |                                                                                                                                   |
|                                             |                                     | 11. System places each player's tiles in their hand.                                                                              |

# Game Play

## Use Case #2: Draw Tile
| Actions performed by player        | Responses from system                                                          |
|------------------------------------|--------------------------------------------------------------------------------|
| 1. Player requests to draw a tile. |                                                                                |
|                                    | 2. System checks number of tiles in player's hand. If >6, distribute new tile. |
## Use Case #3: Play Tile
| Actions performed by player     | Responses from system                                                                                                                                  |
|---------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1. Player chooses tile to play. |                                                                                                                                                        |
|                                 | 2. System checks if tile space is valid (does not attempt to chain 'safe' hotels). If yes, system places tile on board. If no, error message and exit. |
|                                 | 3. System checks if tile starts new chain. If yes, INITIATE USE CASE "Found Corporation". If no, continue.                                              |
|                                 | 4. System checks if merge is needed. If yes, INITIATE USE CASE "Merge chain". If no, exit.                                                             |

## Use Case #4: Found Corporation
| Actions performed by player   | Responses from system                                                                                           |
|-------------------------------|-----------------------------------------------------------------------------------------------------------------|
|                               | 1. System checks number of corporations in play. If <6, system prompts player to choose hotel name. If 6, exit. |
| 2. Player selects hotel name. |                                                                                                                 |
|                               | 3. System assigns hotel name to chain.                                                                          |
|                               | 4. Bank (system) awards "founder's stock" to player, then exits.                                                |

## Use Case #5: Merge Chain
| Actions performed by player               | Responses from system                                                                                                                                                       |
|-------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|                                           | 1. System outputs chains and size involved in merge.                                                                                                                        |
|                                           | 2. System analyzes chain sizes: If sizes are different, largest hotel acquires smaller ones, and skip to step 4. If sizes are the same, prompt player for hotel preference. |
| 3. Player chooses which hotel takes over. |                                                                                                                                                                             |
|                                           | 4. System completes merge with appropriate hotel.                                                                                                                           |
|                                           | 5. System identifies two highest stockholders from chains being taken over.                                                                                                 |
|                                           | 6. If tie for highest holder, bonuses for top two holders will be split evenly between tied players.                                                                        |
|                                           | 7. If tie for second highest holder, second shareholder bonuses will be split between tied players.                                                                         |
|                                           | 8. If only one stockholder in merged chain, holder receives both first and second holder bonuses.                                                                           |
|                                           | 9. Bank (system) pays bonuses to identified players.                                                                                                                        |

## Use Case #6: Merger Stock Disposal
| Actions performed by player                 | Responses from system                                                                                                                                                                                                                               |
|---------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|                                             | 1. System prompts player to hold, sell, or trade stock in merged chain.                                                                                                                                                                             |
| 2. Player identifies hold, sell, or trade.  |                                                                                                                                                                                                                                                     |
|                                             | 3. If player holds, display choice and exit. If sell, bank (system) removes stock from player's holdings and distributes appropriate money and exits. If trade, system removes old stock from player and distributes new stock to player and exits. |

## Use Case #7: Buy Stock
| Actions performed by player                        | Responses from system                                                                                                              |
|----------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|
| 1. Player identifies stock to be purchased.        |                                                                                                                                    |
|                                                    | 2. System checks if chain stock is available for purchase.                                                                         |
|                                                    | 3. System determines price of stock. System outputs stock price and prompts player for stock number.                               |
| 4. Player inputs number of stocks to be purchased. |                                                                                                                                    |
|                                                    | 5. System notes how many stocks have been purchased within player turn. If >3, display error and exit.                             |
|                                                    | 6. System determines price of stock purchase.                                                                                      |
|                                                    | 7. Bank (system) checks if player has sufficient funds. If yes, system distributes stock to player. If no, display error and exit. |

## Use Case #8: Unplayable Tile
| Actions performed by player            | Responses from system                                                                                                              |
|----------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|
| 1. Player identifies unplayable tiles. |                                                                                                                                    |
|                                        | 2. System confirms unplayable tile and removes tile from player's hand. System then instructs player to draw a new tile and exits. |

## Use Case #9: Save Game
| Actions performed by player         | Responses from system                                       |
|-------------------------------------|-------------------------------------------------------------|
| 1. Player chooses to save the game. |                                                             |
|                                     | 2. System requests filename to save as.                     |
| 3. Player provides filename.        |                                                             |
|                                     | 4. System attempts to create file. If fail, then exit.      |
|                                     | 5. System writes as json file structure and returns status. |

## Use Case #10: Load Game
| Actions performed by player                | Responses from system                                    |
|--------------------------------------------|----------------------------------------------------------|
| 1. Player chooses to load a previous game. |                                                          |
|                                            | 2. System prompts for filename.                          |
| 3. Player provides filename.               |                                                          |
|                                            | 4. System checks if file exists. If fail, then exit.     |
|                                            | 5. System reads json file structure and returns game UI. |

# Use Case Diagram

![alt text](images/UseCaseDiagramV3.png)
