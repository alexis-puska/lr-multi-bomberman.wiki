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
|1      |1    |      |      |Draw player type screen|
|1      |2    |      |      |Draw sprite screen     |
|1      |3    |      |      |Draw game option screen|
|1      |4    |      |      |Draw Level selec screen|
|1      |5    |      |      |Draw Wait Player       |
|1      |6    |      |      |Draw Game              |

command to draw game config screen

| OjbType|data |data  |data  | DESCRIPTION           |
|:------:|:---:|:----:|:----:|----------------------:|
|2       |1    |[16 char]|      |player type|
|2       |2    |[16 char]|      |sprite type|
|2       |3    |[4 char] |      |game option|
|2       |4    |[20 char]|      |level info|
|2       |5    |[2 char] |      |NbConnected|

Game draw commande

| OjbType|data |data  |data  | DESCRIPTION           |
|:------:|:---:|:----:|:----:|----------------------:|
|3       |[75 uc]|    |      |grid tab|
|4       |[75 uc]|    |      |bonus tab|
|5       |[16*2 UInt32]|    |      |player position|
|6       |[16 char|||player state|
|7       |game state|time remaining||game state 0 pause 1 game 2 end|



