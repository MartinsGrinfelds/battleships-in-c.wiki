# Battleships
This is a project from 2022. year course "Linux System Programming" at the University of Latvia. As of 2024.06.17 course information is available here: http://selavo.lv/wiki/index.php/LU-LSP-b

An external Google Docs document contained all the relevant information about the project. Due to this external document's possibility of not being available all the time contents were translated from Latvian to English duplicated and improved. As of writing this external documentation is available here: https://docs.google.com/document/d/1XqkAx5J4dOSoVTudjz1aA2vdwITWPxTh7EdjZ2uq83Q/edit

## Game Description
In this game players move around with their ships and shoot other players' ships.

### Rules
The game has 3 states/modes "Lobby", "Ship Placement", and "Main Game". Each state is described below. Players can join the game at any moment but those who join after the lobby closes can only watch the ongoing game.

**Lobby**
Players join the game and choose their names. After entering a name it is possible to chat with other players using a public chat. When enough players are reached server will choose to switch mode to "Ship Placement".

**Ship Placement**
Players place their ships in the game area and are divided into teams.

**Main Game**
The game has turns when each team can do one action. The server chooses one player from a team that will choose an action to do (move the ship or shoot). The server checks whatever winning conditions are met if so then gives out results.

### Playing Area
The game is happening on a two-dimensional area with a maximum size of 255x255. The area can consist of ships, islands, and mines.

|Y\X|X0 |X1 |X2 |.. |XN |
|---|---|---|---|---|---|
|Y0 |   |   |   |   |   |
|Y1 |   |   |   |   |   |
|.. |   |   |   |   |   |
|YM |   |   |   |   |   |

## Technical Implementation
This section is about the different variables rules and packets that the game will use. Names/titles or text with multiple words used in the game should have each word starting with a Capital letter.

### Ships
Ships have different parameters:
- Speed (how many area units can ship move within one turn)
- Shooting range
- Size in length

On area ships have specified:
- Coordinates (ship back x/y)
- Rotation (around ship back)

**Rotation**
|ID|Description|
|--|-----------|
|0 |Up         |
|1 |Right      |
|2 |Down       |
|3 |Left       |

**Ship Types**
|ID|Name      |Speed|Shooting range   |Length|Description                                               |
|--|----------|-----|-----------------|------|----------------------------------------------------------|
|1 |Base Ship |0    |Infinity         |5     |Base Ship has airplanes on-board, limited movement        |
|1 |Battleship|1    |25               |4     |Large and slow, can shoot far away                        |
|1 |Submarine |3    |Infinity Straight|3     |Submarine can shoot torpedos in any direction but straight|
|1 |Small Ship|2    |10               |2     |Faster ship but limited range                             |
|1 |Fast Boat |5    |0                |1     |Can be used for intelligence of FOW                       |