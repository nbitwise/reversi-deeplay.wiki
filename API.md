## Registration
***
**Request**

```json
{
   "command": "registration",
   "nickname": "user"
}
```

**Response**
```json
{
   "status": "success",
   "message": "You was successfully registered"
}
```



**Response**
```json
{
   "status": "fail",
   "message": "not unique username" , "incorrect username"
}
```


# Authorization

***
**Request**

```json
{
   "command": "authorization",
   "nickname": "user"
}
```

**Response**
```json
{
   "status": "success"
}
```

```json
{
   "status": "fail"
   "message": "No such nickname"
}
```

## PlayVsBot

request
{
   "command": "playWithBot"
}

response
{
   "status": "success"
}

# ChooseColor

request
{
   "command": "chooseColor"
   "color": "black", "white"
}

response
{
   "status": "success" 
   "message": "Вы выбрали "color""
}

# ChooseDifficulty

request
{
   "command": "chooseDifficulty"
   "difficulty": "easy", "middle", "hard"
}

response
{
   "status": "success"
   "message: "Вы выбрали сложность "difficulty""
}

# Game vs human
## room creation

request
{
   "command": "createRoom",
   "color": "black",
   "timeControl": "time"
}

response
{
   "status": "success",
   "roomId": "id"
}


request
{
   "command": "createRoom",
   "color": "white",
   "timeControl": "None"
}

response
{
   "status": "success"
   "roomId": "id"
}

request
{
   "command": "createRoom",
   "color": "random"
}

response
{
   "status": "success",
   "roomId": "id"
}

## Поиск подходящей комнаты

request
{
   "command": "findRoom",
   "color": "black"
}

response
{
   "status": "success"
   "availableRooms": [
		     	"roomId": "id",
		     	"timeControl": "None"
		     ]
}

request
{
   "command": "findroom",
   "color": "white"
}

response
{
   "status": "success",
   "roomId": "id"
}


request
{
   "command": "findroom",
   "color": "random"
}

response
{
   "status": "success",
   "roomId": "id"
}


request
{
   "command": "findroom",
   "color": "black"
}

response
{
   "status": "fail",
   "message": "No such room",
   "availableRooms": [
		     	{
			    "roomId": "id",
		     	    "opponentColor": "black"
			}
		     ]
}

request
{
   "command": "findroom",
   "roomId" : "id"
}

response
{
   "status": "success"
}

request
{
   "command": "findroom",
   "roomId" : "id"
}

response
{
   "status": "fail",
   "message": "No such room"
}

##  disconnection from the game

request
{
   "command": "disconnect",
   "roomId" : "id",
   "playerId" : "id"
}

response
{
   "status": "success"
}

#  Game
##  Move in game

request
{
   "command": "makeMove",
   "playerId" : "id",
   "roomId" : "id",
   "row": "row",
   "col" : "col"
}

response
{
   "status": "success",
   "board": "board"
}

response
{
   "status": "fail",
   "message": "not your turn"
}

# Game_over

Предложить рематч
request
{
   "command": "wantReMatch"
}

response оппонент согласен/оппонент бот(согласен автоматически)
{
   "status": "startNewGameVsBot", "startNewGameVsHuman"
}

response оппонент отказался
{
   "status": "success",
   "message": "другой игрок отказался от новой игры"
}

Вам предложили рематч 
response
{
   "status": "DoYouWantReMatch"
   "message": "Вам предложили сыграть снова"
}

request вы согласны
{
   "command": "wantReMatch"
}

response
{
   "status" "startNewGameBot", "startNewGameHuman"
}

request вы не согласны
{
   "command": "DontWantReMatch"
}

response
{
   "status" "mainMenu"
}