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

| OjbType|data |data  |data  | DESCRIPTION           |
|:------:|:---:|:----:|:----:|----------------------:|
|3||||time/new cycle/gameState(pause/in game/end)|
|4       |[735 char]|    |      |grid tab|
|5       |[735 char]|    |      |bonus tab|
|6       |[16*2 UInt32]|   |      |player how draw it|
|7       |[16 char]| | |player state|
|8| | | |game state time remaining game state 0 pause 1 game 2 end|
|9| | | |new empty element|
|10| | | |rail|
|11| | | | trolley |
|12| | | | button |
|13| | | | burnlouis |
|14| | | | burnbonus |
|15| | | | burnwall |
|16| | | | exposion |
|17| | | | popbonus |
|18| | | | suddentdeath |
|19| | | | bombe |
|20| | | |hole|
|21| | | |mine|
|22| | | |teleporter|