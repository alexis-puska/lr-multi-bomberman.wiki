**NETWORK PROTOCOL**
===============================

**Request** 

HEADER

|Request number  |Type                  |
|:--------------:|:--------------------:|
|4 Bytes (Uint32)|1 Byte (unsigned char)|

Example :

|Request number  |Type                  |Number of object/DATA|DATA/[OBJECTS]/NONE|
|:--------------:|:--------------------:|:-------------------:|:-----------------:|
|4 Bytes (Uint32)|1 Byte (unsigned char)|1 Byte (char)        |1Byte/[obj1; obj2] |

**SERVER PART**

|Request number  |Type                  |data            |data               | DESCRIPTION           |
|:--------------:|:--------------------:|:--------------:|:-----------------:|----------------------:|
|req num         |0                     |0               |free slot for gamer|Hello request          |
|req num         |0                     |1               |                   |Server full error      |
|req num         |0                     |2               |                   |Server in game error   |
|req num         |1                     |1               |X                  |Ack number of player   |
|req num         |1                     |2               |X                  |error nb slot available|
|req num         |2                     |number of object|[objects]          |Send command to client |

**CLIENT PART**

|Request number  |Type                  |data              |data               | DESCRIPTION           |
|:--------------:|:--------------------:|:----------------:|:-----------------:|----------------------:|
|req num         |0                     |number of human   |NONE               |response hello         |
|req num         |1                     |number of human   |NONE               |Disconnection          |
|req num         |2                     |number of keystate|[keystate Uint16]  |send keystate to server |

**Object send by server**

command to draw screen

|OjbType|data |data  |data  | DESCRIPTION           |
|:-----:|:---:|:----:|:----:|----------------------:|
|1      |1    |      |      |Draw Wait Player       |
|1      |2    |      |      |Draw player type screen|
|1      |3    |      |      |Draw sprite screen     |
|1      |4    |      |      |Draw game option screen|
|1      |5    |      |      |Draw Level selec screen|
|1      |6    |      |      |Draw Game              |

command to draw game config screen

| OjbType|data |data  |data  | DESCRIPTION           |
|:------:|:---:|:----:|:----:|----------------------:|
|2       |1    |[2 char] |      |NbConnected|
|2       |2    |[16 char]|      |player type|
|2       |3    |[16 char]|      |sprite type|
|2       |4    |[4 char] |      |game option|
|2       |5    |[20 char]|      |level info|


Game draw commande

| OjbType|data         |data  |data  |data  | DESCRIPTION           | length |
|:------:|:-----------:|:----:|:----:|:----:|----------------------:|:-:|
|3       |tick remain Uint16| char new cycle| char game state| | | 5 |
|4       |[735 char]   |    |      | |grid tab| 736 |
|5       |[735 char]   |    |      | |bonus tab| 736 |
|6       |posX Uint16(float)| posY Uint16(float)|UInt16 sprite|Sint16 louis char spaceship|player how draw it| 10 |
|7       |[16 char]    | | | |player state| 17 |
|8       |index Uint16 | | | |new empty element| 3 |
|9       |index Uint16 | sprite char| | |rail | 4 |
|10      |posX Uint16(float)| posY Uint16(float)| sprite char| | trolley| 6 |
|11      |index Uint16 | sprite char| sprite char| | button | 4 |
|12      |posX Uint16(float)| posY Uint16(float)| sprite char| | burnlouis | 6 |
|13      |index Uint16 | sprite char| | | burnbonus| 4 |
|14      |index Uint16 | sprite char| | | burnwall| 4 |
|15      |index Uint16 | type char| sprite : char| | explosion| 5 |
|16      |index Uint16 | sprite char| | | popbonus| 4 |
|17      |Uint16 float | posY Uint16(float)| sprite : char | | suddentdeath | 6 |
|18      |posX Uint16(float)|posY Uint16(float) |type : char |sprite : char| bombe | 7 |
|19      |index Uint16 | sprite char| | |hole| 4 |
|20      |index Uint16 |sprite char| | |mine| 4 |
|21      |index Uint16 |sprite char| | |teleporter|4|
|22      |posX Uint16(float)|posY Uint16(float) | | | ghost|5|
|23      |musique char | start/stop char | | | musique|3|
|24      |sound char |channel char | start stop char| | play Sound X - Stop / start|4|
|25      |index Uint16 | | | | a bonus appear|3|
|26      |index Uint16 | | | | a bonus is take / burn|3|


- 0 - bip
- 1 - bounce
- 2 - sound_burn
- 3 - sound_cancel
- 4 - sound_end
- 5 - sound_fire
- 6 - sound_hole1
- 7 - sound_hole2
- 8 - sound_hole3
- 9 - sound_kick
- 10 - sound_louis
- 11 - sound_mine
- 12 - sound_teleporter_close
- 13 - sound_teleporter_open
- 14 - sound_valide