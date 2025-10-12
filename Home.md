# About Battleships
This is a project from 2022. year course "Linux System Programming" at the University of Latvia. As of 2024.06.17 course information is available here: http://selavo.lv/wiki/index.php/LU-LSP-b.

An external Google Docs document contained all the relevant information about the project. Due to this external document's possibility of not being available all the time contents were translated from Latvian to English duplicated and improved. As of writing this external documentation is available here: https://docs.google.com/document/d/1XqkAx5J4dOSoVTudjz1aA2vdwITWPxTh7EdjZ2uq83Q/edit.

**This documentation is a one-pager. Everything about functionality should be here. Each functionality will have an ID to relate it to code and task tickets.**

## ID Format (**From now use IDs only from Jira**)
> This Wiki consists of both types of IDs: In specified format, and format from Jira.

Include IDs into Wiki for traceability ~Format CAT-XXXX~ **IDs generated within Jira**
* ~CAT: A four-letter abbreviation that represents a broader category of functionality within the code:~
* Epic types (Jira):
  * DATA (**Data Storage**): For data structures, storage, or manipulation.
  * LOGC (**Core Logic**): For core logic, algorithms, and processing.
  * INTR (**User Interaction**): For user interactions, input handling, and UI elements.
  * OTHR (**Other Tasks**): For other things that don’t fit a specific category (**USE RARE**).
* ~XXXX: A unique four-digit number. This number should be unique across **all** categories.~

# Game Description
In this game players move around with their ships and shoot other players' ships. The game has 3 states "Lobby", "Ship Placement", and "Main Game". Each state is described below. Players can join the game at any moment but those who join after the lobby closes can only watch the ongoing game.

## Lobby
1. Players join the game and enter their names. (**_INTR-0000_**)
   - The player cannot register with a name that is already registered. (**_LOGC-0001_**)
   - Name should be in length from 1 to 20 characters. (**_LOGC-0037_**)
2. After registration, the main game window opens. (**_INTR-0025_**)
   - Map at the top left (shows map and objects in it). (**_INTR-0026_**)
   - Chat window at the bottom left (shows sender, receiver, and message). (**_INTR-0027_**)
   - The status bar on the right side shows: (**_INTR-0028_**)
      - Player name.
      - Player ID.
      - List of other player names and their team IDs.
      - Number of team ships.
      - Number of enemy ships.
      - Message from the server (status on what to do).
      - Message from client app (what is currently happening).
3. Chatting with other players using a public chat is possible. (**_INTR-0002_**)
   1. The player can choose the recipient from a list of all players. (**_INTR-0003_**)
   2. After choosing the recipient, the player can enter and send a message. (**_INTR-0004_**)
   3. The recipient sees the sender and message. (**_INTR-0005_**)
4. When enough players are reached, the server will switch to "Ship Placement" mode. (**_LOGC-0006_**)
   1. The server waits for 30 seconds after players have joined before starting the next stage. A new player resets the timer. (**_LOGC-0007_**)

## Ship Placement
1. The player can place a ship. (**_INTR-0008_**)
   1. Depending on team count there will be 20x20 squares on each map corner to place ships and not interfere with enemy.
   2. The player clicks on the map grid, and the ship's location appears on the map. (**_INTR-0009_**)
   3. The player can rotate the ship by pressing the button 'R'. The player can confirm the ship location with ENTER. (**_INTR-0010_**)
2. After everyone has placed ships, the server proceeds to the "Main Game" phase. (**_LOGC-0011_**)

## Main Game
1. The game happens in turns. Each turn a player from a different team will act. If there are multiple players in team second player will have to wait till one round of teams has done moves. (**_LOGC-0012_**)
2. Active player receives a notification to do a move. (**_INTR-0013_**)
   1. The player can choose a ship with Numpad. When pressing ENTER confirms the selection. (**_INTR-0014_**)
   2. The player can move with a ship within range by arrow keys. The ship can move a square if pointed same direction as the clicked arrow. The ship can turn by 90 degrees but cannot move by 180 degrees. One turn costs a move. (**_INTR-0015_**)
   3. The player can click on the square to shoot if the square is in range and there is a move left. (**_INTR-0016_**)
   4. The player can end the turn by pressing ENTER. (**_INTR-0017_**)
3. The game ends when 150 turns have passed or only one team ships are left in the game. (**_LOGC-0018_**)
4. Players see a message about the winner. (**_INTR-0029_**)

# Different Requirements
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
- If the sequence number reaches the maximum value it starts again from 0.
- The packet is invalid if the sequence number is lower than previously received (except if it is 0).
- The packet is invalid if the checksum is wrong.
- Damaged ship cannot move.
- Ship cannot move into an occupied field.
- Min map size is 40x40.
- Min team count is 2, max team count is 4.

## Ship Properties (object_type)
|ID|Name      |Speed|Shooting range   |Length|Description                                               |
|--|----------|-----|-----------------|------|----------------------------------------------------------|
|1 |Base Ship |0    |Infinity         |5     |Base Ship has airplanes on-board, limited movement        |
|2 |Battleship|1    |25               |4     |Large and slow, can shoot far away                        |
|3 |Submarine |3    |Infinity Straight|3     |Submarine can shoot torpedos in any direction but straight|
|4 |Small Ship|2    |10               |2     |Faster ship but limited range                             |
|5 |Fast Boat |5    |0                |1     |Can be used for intelligence of FOW                       |

# Data Storage
## Map Object (**_DATA-0019_**)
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

## Player (**_DATA-0020_**)
|Type   |Variable name         |Description       |
|-------|----------------------|------------------|
|int    |socket_nr             |Socket Nr         |
|uint8_t|id                    |Player ID         |
|uint8_t|team_id               |Team ID           |
|uint8_t|status                |Player status     |
|char   |username[MAX_USERNAME]|Player name       |

### Player Status (player_status)
|ID|Description                                            |
|--|-------------------------------------------------------|
|0 |Undefined                                              |
|1 |New - player to register name                          |
|2 |Registered - player registered with name               |
|3 |Observer - player is in observer mode                  |
|4 |Disconnected - player disconnected mid-game or in lobby|

# Communication Protocole
**_Note that when a packet is mentioned it is not an OSI layer 2 packet but rather an array of data received using a TCP connection and how to process it within software._**

- When the client makes a TCP connection with the server, the client sends a HELLO packet with the player's name. The server then responds with an ACK packet containing the player ID and team ID. The client then waits for the next packets. (**_INTR-0000_**)

## Generic Packet (**_DATA-0021_**)
This packet is an encapsulation for different-sized packets used by the game. The variable structure is used to reduce architecture empty padding.
|Type    |Variable name        |Description                                                                                                          |
|--------|---------------------|---------------------------------------------------------------------------------------------------------------------|
|uint32_t|sequence_number      |Can be used to test if the packet number is correct                                                                  |
|size_t  |content_size         |Refers to how large packet content will be                                                                           |
|uint8_t |packet_type_id       |Notes sub-packet (struct) type within the content                                                                    |
|uint8_t |checksum             |Calculated by XORing (^=) 00000000 with each byte within this packet from start till sub-packet end (except checksum)|
|char    |content[content_size]|Sub-packet                                                                                                           |

## Packet Types
|ID|Packet type |Description                                                                            |
|--|------------|---------------------------------------------------------------------------------------|
|0 |HELLO       |The client asks the server to join the game                                            |
|1 |ACK         |Server responds that the player is added successfully or failed to add                 |
|2 |MESSAGE     |Textual message either from the player or server                                       |
|3 |STATE       |State of the game and information is being sent within the setup and game phases       |
|4 |YOU_PLACE   |The server informs the client to place a specific ship                                 |
|5 |I_PLACE     |The client sends information about where to place the ship                             |
|6 |YOU_GO      |The server informs the client that an action can be performed                          |
|7 |I_GO        |The client informs the server about the performed action                               |
|8 |END_GAME    |When the server decides that there is a winner this information is sent out            |

## Packet (0) HELLO (**_DATA-0022_**)
|Type    |Variable name    |Description         |
|--------|-----------------|--------------------|
|uint8_t |name_length      |Player name length  |
|char    |name[name_length]|Player nickname     |

### Rules
- After the client gets a TCP connection to the server it should send this packet that contains the player's chosen name.
- The max name can be only 30 characters for displaying the name correctly.

## Packet (1) ACK (**_DATA-0023_**)
|Type   |Variable name |Description     |
|-------|--------------|----------------|
|uint8_t|player_id     |Unique player ID|
|uint8_t|team_id       |Player team ID  |
|uint8_t|message_length|Message length  |
|char   |message       |Message         |

### Rules
- Server sends client unique player ID.
- The server sends the client team ID based on the player count of each team.
- If a player joins too late or the server is full then the team ID is 0 and the player is an observer.
- If player_id is 0 then the connection failed.
- Message can contain connection failure description.

## Packet (2) MESSAGE (**_DATA-0024_**)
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

### Rules
- If the sender ID is 0, the sender is the server.
- If the receiver ID is 0 then the message is for everyone.
- The server needs to process messages accordingly.
- Different message types should be shown according to UI.

## Packet (3) STATE (**_DATA-0031_**)
|Type     |Variable name            |Description        |
|---------|-------------------------|-------------------|
|uint8_t  |map_width                |Width units of map |
|uint8_t  |map_height               |Height units of map|
|uint8_t  |status                   |Game status        |
|uint8_t  |object_count             |Object count       |
|MapObject|map_objects[object_count]|Map objects        |
|uint8_t  |player_count             |Player count       |
|Player   |players[player_count]    |Players in game    |

### STATE packet rules
- The server informs players of the state of the game.
- Status: 0=Lobby, 1=Ship Placement, 2=Main Game.
- Enemy should receive information about ships only in view range. (**_BIC-73_**)

## Packet (4) YOU_PLACE (**_DATA-0032_**)
|Type   |Variable name|Description|
|-------|-------------|-----------|
|uint8_t|player_id    |Player ID  |
|uint8_t|ship_type    |Ship type  |

### Rules
- Server informs a player about ship types to place (sends multiple packets).

## Packet (5) I_PLACE (**_DATA-0033_**)
_This packet uses Map Object struct to mark ship type, coordination, and rotation._

## Packet (6) YOU_GO (**_DATA-0034_**)
|Type   |Variable name|Description|
|-------|-------------|-----------|
|uint8_t|player_id    |Player ID  |

## Packet (7) I_GO (**_DATA-0035_**)
|Type   |Variable name|Description                      |
|-------|-------------|---------------------------------|
|uint8_t|player_id    |Player ID                        |
|uint8_t|action       |Either move or shoot             |
|uint8_t|x            |Coordinate X to affect           |
|uint8_t|y            |Coordinate Y to affect           |

### Action (action)
|ID|Description|
|--|-----------|
|0 |Move       |
|1 |Shoot      |

### Rules
- The server has to validate the action.

## Packet (8) END_GAME (**_DATA-0036_**)
|Type   |Variable name |Description                               |
|-------|--------------|------------------------------------------|
|uint8_t|winner_id     |Winner player ID                          |
|uint8_t|winner_team_id|Winner team ID                            |