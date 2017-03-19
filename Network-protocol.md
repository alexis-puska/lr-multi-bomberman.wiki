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
|3       |             | | | |time / new cycle / gameState (pause / in game / end)| X |
|4       |[735 char]   |    |      | |grid tab| 736 |
|5       |[735 char]   |    |      | |bonus tab| 736 |
|6       |[16*2 UInt32]|   |      | |player how draw it| X |
|7       |[16 char]    | | | |player state| 17 |
|8       |index Uint16 | | | |new empty element| 3 |
|9       |index Uint16 | sprite char| | |rail | 4 |
|10      |posX Uint32(float)| posY Uint32(float)| sprite char| | trolley| 10 |
|11      |index Uint16 | sprite char| sprite char| | button | 4 |
|12      |posX Uint32(float)| posY Uint32(float)| sprite char| | burnlouis | 10 |
|13      |index Uint16 | sprite char| | | burnbonus| 4 |
|14      |index Uint16 | sprite char| | | burnwall| 4 |
|15      |index Uint16 | type char| sprite : char| | explosion| 5 |
|16      |index Uint16 | sprite char| | | popbonus| 4 |
|17      |Uint32 float | posY Uint32(float)| sprite : char | | suddentdeath | 10 |
|18      |posX Uint32(float)|posY Uint32(float) |type : char |sprite : char| bombe | 11 |
|19      |index Uint16 | sprite char| | |hole| 4 |
|20      |index Uint16 |sprite char| | |mine| 4 |
|21      |index Uint16 |sprite char| | |teleporter|4|