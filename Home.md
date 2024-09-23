# About Battleships
This is a project from 2022. year course "Linux System Programming" at the University of Latvia. As of 2024.06.17 course information is available here: http://selavo.lv/wiki/index.php/LU-LSP-b.

An external Google Docs document contained all the relevant information about the project. Due to this external document's possibility of not being available all the time contents were translated from Latvian to English duplicated and improved. As of writing this external documentation is available here: https://docs.google.com/document/d/1XqkAx5J4dOSoVTudjz1aA2vdwITWPxTh7EdjZ2uq83Q/edit.

**This documentation is a one-pager. Everything about functionality should be here. Each functionality will have an ID to relate it to code and task tickets.**

## ID Format

Format: CAT-XXXX
* CAT: A four-letter abbreviation that represents a broader category of functionality within the code:
  * DATA: For anything related to data structures, storage, or data manipulation.
  * LOGC: For core logic, algorithms, and processing.
  * INTR: For user interactions, input handling, and UI elements.
  * OTHR: For other things that don’t fit a specific category (**USE RARE**).
* XXXX: A unique four-digit number. This number should be unique across **all** categories.

# Game Description
In this game players move around with their ships and shoot other players' ships. The game has 3 states "Lobby", "Ship Placement", and "Main Game". Each state is described below. Players can join the game at any moment but those who join after the lobby closes can only watch the ongoing game.

## Lobby
1. Players join the game and choose their names. (**_INTR-0000_**)
   - The player cannot register with a name that is already registered. (**_LOGC-0001_**)
2. After entering a name it is possible to chat with other players using a public chat. (**_INTR-0002_**)
   1. The player can choose the recipient from a list of all players. (**_INTR-0003_**)
   2. After choosing the recipient, the player can enter and send a message. (**_INTR-0004_**)
   3. The recipient sees the sender and message. (**_INTR-0005_**)
3. When enough players are reached, the server will switch to "Ship Placement" mode. (**_LOGC-0006_**)
   1. The server waits for 30 seconds after players have joined before starting the next stage. A new player resets the timer. (**_LOGC-0007_**)

## Ship Placement
1. The player receives a notification to place a ship. (**_INTR-0008_**)
   1. The player clicks on the map grid and the ship location appears on the map. (**_INTR-0009_**)
   2. The player can rotate the ship by pressing the button 'R'. The player can confirm the ship location with ENTER. (**_INTR-0010_**)
2. After everyone placed ships server proceeds to the "Main Game" phase. (**_LOGC-0011_**)

## Main Game (OMG kā es šito gribu LIVE mode taisīt, nevis turn-based)
1. The game happens in turns. Each turn a player from a different team will act. If there are multiple players in team second player will have to wait till one round of teams has done moves. (**_LOGC-0012_**)
2. Active player receives a notification to do a move. (**_INTR-0013_**)
   1. The player can choose a ship with Numpad. When pressing ENTER confirms the selection. (**_INTR-0014_**)
   2. The player can move with a ship within range by arrow keys. The ship can move a square if pointed same direction as the clicked arrow. The ship can turn by 90 degrees but cannot move by 180 degrees. One turn costs a move. (**_INTR-0015_**)
   3. The player can click on the square to shoot if the square is in range and there is a move left. (**_INTR-0016_**)
   4. The player can end the turn by pressing ENTER. (**_INTR-0017_**)
3. The game ends when 150 turns have passed or only one team ships are left in the game. (**_LOGC-0018_**)

# Different Assumptions (not-functional)
- Although a map is a 2D array of data it is important NOT to send information about empty squares over the network as that would be a waste of bandwidth and processing power.
|Y\X|X0 |X1 |X2 |.. |XN |
|---|---|---|---|---|---|
|Y0 |   |   |   |   |   |
|Y1 |   |   |   |   |   |
|.. |   |   |   |   |   |
|YM |   |   |   |   |   |
- Names/titles or text with multiple words used in the game should have each word starting with a Capital letter.
- Numbers are in network byte order (Big-Endian).
- Length of some content doesn't include character \0 at the end of content.
- After printable or string-type content we must ensure that there is binary zero at the end \0.
- Regular update messages are sent out 1 time a second.
- Player status 0 means "not ready" while 1 is "ready".

# TEMP SECTION
### Object Types (object_type)
|ID|Name      |Speed|Shooting range   |Length|Description                                               |
|--|----------|-----|-----------------|------|----------------------------------------------------------|
|1 |Base Ship |0    |Infinity         |5     |Base Ship has airplanes on-board, limited movement        |
|2 |Battleship|1    |25               |4     |Large and slow, can shoot far away                        |
|3 |Submarine |3    |Infinity Straight|3     |Submarine can shoot torpedos in any direction but straight|
|4 |Small Ship|2    |10               |2     |Faster ship but limited range                             |
|5 |Fast Boat |5    |0                |1     |Can be used for intelligence of FOW                       |

## Ships
Ships have different parameters:
- Speed (how many map units can ship move within one turn).
- Shooting range.
- Size in length.

On the map ships have specified:
- Coordinates (ship back x/y).
- Rotation (around ship back).

### Ship Rules
- Damaged ship cannot move.
- Ship cannot move into an occupied field.

### Other rules
- When buying a power-up it is counted as action.

# Data Storage
## Map Objects (**_DATA-0019_**)
|Type   |Variable name|Description       |
|-------|-------------|------------------|
|uint8_t|object_type  |Type of object    |
|uint8_t|x            |X coordinate      |
|uint8_t|y            |Y coordinate      |
|uint8_t|rotation     |Object rotation   |
|uint8_t|team_id      |Object owner ID   |
|uint8_t|info         |Ship damage       |

### Object Types (object_type)
|ID|Name           |Description                                                  |
|--|---------------|-------------------------------------------------------------|
|1 |Base Ship      |Base Ship has airplanes on board, limited movement           |
|2 |Battleship     |Large and slow, can shoot far away                           |
|3 |Submarine      |Submarine can shoot torpedos in any direction but straight   |
|4 |Small Ship     |Faster ship but limited range                                |
|5 |Fast Boat      |Can be used for the intelligence of FOW                      |
|..|..             |..                                                           |
|10|Island         |Simple island                                                |
|11|Rocks          |Rocks in sea                                                 |
|12|Fish           |Big fish **NOT IMPLEMENTED FOR REALISM**                     |
|13|Missed Hit     |Marked square with missed hit **NOT IMPLEMENTED FOR REALISM**|
|14|Hit Square     |Shown as X on the map where the ship is hit                  |
|..|..             |..                                                           |
|20|Mine           |Mine in sea                                                  |
|21|Power-Up Mine  |Mine to buy/collect                                          |
|22|Rocket         |Rocket that is flying                                        |
|23|Power-Up Rocket|Rocket to buy/collect                                        |
|24|Airplane       |Airplane launched from base ship                             |

### Rotation (rotation)
|ID|Description|
|--|-----------|
|0 |Up         |
|1 |Right      |
|2 |Down       |
|3 |Left       |

### Ship Damage (info)
Byte bitmask flag value (1=damaged, 0=undamaged). Ship segments start from the tail.
|Value|Description                          |
|-----|-------------------------------------|
|128  |Reserved                             |
|64   |Reserved                             |
|32   |Reserved                             |
|16   |Ship 5th segment damaged             |
|8    |Ship 4th segment damaged             |
|4    |Ship 3rd segment damaged             |
|2    |Ship 2nd segment damaged             |
|1    |Ship 1st segment (tail) damaged      |

# Protocole
**_Note that when a packet is mentioned it is not an OSI layer 2 packet but rather an array of data received using a TCP connection and how to process it within software._**

- When the client makes a TCP connection with the server, the client sends a HELLO packet with the player's name. The server then responds with an ACK packet containing the player ID and team ID. The client then waits for the next packets. (**_INTR-0000_**)

## Structures Used By Packets
### Player
|Type   |Variable name                  |Description       |
|-------|-------------------------------|------------------|
|uint8_t|player_id                      |Player ID         |
|uint8_t|team_id                        |Team ID           |
|uint8_t|player_status                  |Player status     |
|uint8_t|player_name_length             |Player name length|
|char   |player_name[player_name_length]|Player name       |

### Ship
|Type   |Variable name|Description           |
|-------|-------------|----------------------|
|uint8_t|ship_type    |Type of the ship      |
|uint8_t|tail_x       |Ship tail x coordinate|
|uint8_t|tail_y       |Ship tail y coordinate|
|uint8_t|rotation     |Ship rotation         |
|uint8_t|team_id      |Team ID               |
|uint8_t|damage       |Ship damage           |

## Generic Packet
This packet is an encapsulation for different-sized packets used by the game. The variable structure is used to reduce architecture empty padding.
|Type    |Variable name        |Description                                                                                                          |
|--------|---------------------|---------------------------------------------------------------------------------------------------------------------|
|uint32_t|sequence_number      |Can be used to test if the packet number is correct                                                                  |
|uint32_t|content_size         |Refers to how large packet content will be                                                                           |
|uint8_t |packet_type_id       |Notes sub-packet (struct) type within the content                                                                    |
|uint8_t |checksum             |Calculated by XORing (^=) 00000000 with each byte within this packet from start till sub-packet end (except checksum)|
|char    |content[content_size]|Sub-packet                                                                                                           |

### Generic packet rules
- If the sequence number reaches the maximum value it starts again from 0.
- The packet is invalid if the sequence number is lower than previously received (except if it is 0).
- The packet is invalid if the checksum is wrong.

## Packet Types
|ID|Packet type |Description                                                                            |
|--|------------|---------------------------------------------------------------------------------------|
|0 |HELLO       |The client asks the server to join the game                                            |
|1 |ACK         |Server responds that the player is added successfully                                  |
|2 |MESSAGE     |Textual message either from the player or server                                       |
|3 |LOBBY_STATUS|Information about players joined and their status                                      |
|4 |READY       |The client sends the readiness status                                                  |
|5 |STATUS      |The server decides when to change game status either to "Ship Placement" or "Main Game"|
|6 |STATE       |State of the game and information is being sent within the setup and game phases       |
|7 |YOU_PLACE   |The server informs the client to place a specific ship                                 |
|8 |I_PLACE     |The client sends information about where to place the ship                             |
|9 |YOU_GO      |The server informs the client that an action can be performed                          |
|10|I_GO        |The client informs the server about the performed action                               |
|11|END_GAME    |When the server decides that there is a winner this information is sent out            |

## Packet (0) HELLO
|Type    |Variable name    |Description         |
|--------|-----------------|--------------------|
|uint8_t |name_length      |Player name length  |
|char    |name[name_length]|Player nickname     |

### HELLO packet rules
- After the client gets a TCP connection to the server it should send this packet that contains the player's chosen name.
- The max name can be only 30 characters for displaying the name correctly.

## Packet (1) ACK
|Type   |Variable name|Description     |
|-------|-------------|----------------|
|uint8_t|player_id    |Unique player ID|
|uint8_t|team_id      |Player team ID  |

### ACK packet rules
- Server sends client unique player ID.
- Server sends client team ID based on player count in each team.
- If a player joins too late or the server is full then the team ID is 0 and the player is an observer.
- If player_id is 0 then the connection failed.

## Packet (2) MESSAGE
|Type   |Variable name          |Description     |
|-------|-----------------------|----------------|
|uint8_t|message_type           |Type of message |
|uint8_t|sender_id              |Sender ID       |
|uint8_t|receiver_id            |Receiver ID     |
|uint8_t|message_length         |Message length  |
|char   |message[message_length]|Message         |

|Message type|Description                                                                                 |
|------------|--------------------------------------------------------------------------------------------|
|0           |Global system messages                                                                      |
|1           |Player sent message                                                                         |
|2           |Timer message. How much till the game ends                                                  |
|3           |Message of a player status. Hits in target, hits missed, points, available options/power-ups|

### MESSAGE packet rules
- If the sender ID is 0, the sender is the server.
- If the receiver ID is 0 then the message is for everyone.
- The server needs to process messages accordingly.
- Different message types should be shown according to UI.

## Packet (3) LOBBY_STATUS
|Type   |Variable name          |Description     |
|-------|-----------------------|----------------|
|uint8_t|player_count           |Player count    |
|Player |players[player_count]  |Players in lobby|

### LOBBY_STATUS packet rules
- Regular update message.

## Packet (4) READY
|Type   |Variable name|Description        |
|-------|-------------|-------------------|
|uint8_t|player_id    |Player ID          |
|uint8_t|player_status|Players status code|

### READY packet rules
- Player informs about status.
- This is used within the lobby.

## Packet (5) STATUS
|Type   |Variable name|Description        |
|-------|-------------|-------------------|
|uint8_t|map_width    |Width units of map |
|uint8_t|map_height   |Height units of map|
|uint8_t|status       |Game status        |

### STATUS packet rules
- Server informs players about the game status change.
- 0=Lobby, 1=Ship Placement, 2=Main Game.

## Packet (6) STATE
|Type   |Variable name            |Description        |
|-------|-------------------------|-------------------|
|uint8_t|map_width                |Width units of map |
|uint8_t|map_height               |Height units of map|
|uint8_t|map[map_width*map_height]|Map to display     |
|uint8_t|ship_count               |Alive ship count   |
|Ship   |ships[ship_count]        |Alive ships        |
|uint8_t|player_count             |Player count       |
|Player |players[player_count]    |Players in game    |

## Packet (7) YOU_PLACE
|Type   |Variable name|Description|
|-------|-------------|-----------|
|uint8_t|player_id    |Player ID  |
|uint8_t|ship_type    |Ship type  |

### YOU_PLACE packet rules
- Server informs a player to place a ship.

## Packet (8) I_PLACE
**This packet uses Ship struct with damage=0**

## Packet (9) YOU_GO
**This packet uses Ship struct**

### YOU_GO rules
- Server informs a player which ship can be moved.
- If there is damage, the ship cannot be moved but only used for shooting.

## Packet (10) I_GO
|Type   |Variable name|Description                               |
|-------|-------------|------------------------------------------|
|uint8_t|player_id    |Player ID                                 |
|uint8_t|action       |Action that is either rotation or gun type|
|uint8_t|x            |Coordinate X to affect                    |
|uint8_t|y            |Coordinate Y to affect                    |

### I_GO rules
- The server has to validate the action.
- The Rotation table corresponds to a specific movement.
- Action (Objects) table defines other possible actions.

## Packet (11) END_GAME
|Type   |Variable name |Description                               |
|-------|--------------|------------------------------------------|
|uint8_t|winner_id     |Winner player ID                          |
|uint8_t|winner_team_id|Winner team ID                            |