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


## Authorization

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

***
**Request**

```json
{
   "command": "playWithBot"
}
```

***
**Response**

```json
{
   "status": "success"
}
```

## ChooseColor

***
**Request**

```json
{
   "command": "chooseColor"
   "color": "black", "white"
}
```

**Response**
```json
{
   "status": "success" 
   "message": "Вы выбрали "color""
}
```

## ChooseDifficulty

***
**Request**

```json
{
   "command": "chooseDifficulty"
   "difficulty": "easy", "middle", "hard"
}
```

**Response**
```json
{
   "status": "success"
   "message: "Вы выбрали сложность "difficulty""
}
```

## GameVsHuman
### room creation

***
**Request**

```json
{
   "command": "createRoom",
   "color": "black",
   "timeControl": "time"
}
```

**Response**
```json
{
   "status": "success",
   "roomId": "id"
}

```

***
**Request**

```json
{
   "command": "createRoom",
   "color": "white",
   "timeControl": "None"
}
```

**Response**
```json
{
   "status": "success"
   "roomId": "id"
}
```

***
**Request**

```json
{
   "command": "createRoom",
   "color": "random"
}
```

**Response**
```json
{
   "status": "success",
   "roomId": "id"
}
```

## Поиск подходящей комнаты

***
**Request**

```json
{
   "command": "findRoom",
   "color": "black"
}
```

**Response**
```json
{
   "status": "success"
   "availableRooms": [
		     	"roomId": "id",
		     	"timeControl": "None"
		     ]
}
```

***
**Request**

```json
{
   "command": "findroom",
   "color": "white"
}
```

**Response**
```json
{
   "status": "success",
   "roomId": "id"
}
```

***
**Request**

```json
{
   "command": "findroom",
   "color": "random"
}
```

**Response**
```json
{
   "status": "success",
   "roomId": "id"
}
```

***
**Request**

```json
{
   "command": "findroom",
   "color": "black"
}
```

**Response**
```json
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
```

***
**Request**

```json
{
   "command": "findroom",
   "roomId" : "id"
}
```

**Response**
```json
{
   "status": "success"
}
```

***
**Request**

```json
{
   "command": "findroom",
   "roomId" : "id"
}
```

**Response**
```json
{
   "status": "fail",
   "message": "No such room"
}
```

##  disconnection from the game

***
**Request**

```json
{
   "command": "disconnect",
   "roomId" : "id",
   "playerId" : "id"
}
```

**Response**
```json
{
   "status": "success"
}
```

#  Game
##  Move in game

***
**Request**

```json
{
   "command": "makeMove",
   "playerId" : "id",
   "roomId" : "id",
   "row": "row",
   "col" : "col"
}
```

**Response**
```json
{
   "status": "success",
   "board": "board"
}
```

**Response**
```json
{
   "status": "fail",
   "message": "not your turn"
}
```

# Game_over

Предложить рематч

***
**Request**

```json
{
   "command": "wantReMatch"
}
```

**Response**
```json
{
   "status": "startNewGameVsBot", "startNewGameVsHuman"
}
```

**Response**
```json
{
   "status": "success",
   "message": "другой игрок отказался от новой игры"
}
```

Вам предложили рематч 

**Response**
```json
{
   "status": "DoYouWantReMatch"
   "message": "Вам предложили сыграть снова"
}
```

***
**Request**

```json
{
   "command": "wantReMatch"
}

**Response**
```json
{
   "status": "startNewGameBot", "startNewGameHuman"
}
```

***
**Request**

```json
{
   "command": "DontWantReMatch"
}
```

**Response**
```json
{
   "status": "mainMenu"
}
```

## Посмотреть свободные комнаты

***
**Request**

```json
{
   "command": "viewAvailableRooms"
}
```

**Response**
```json
{
   "status": "success",
   "message": "Список ID свободных комнат"
}
```

## Посмотреть комнаты в игре

***
**Request**

```json
{
   "command": "viewStartedGames"
}
```

**Response**
```json
{
   "status": "success",
   "message": "Список комнат где идет игра"
}
```

**Response**
```json
{
   "status": "fail",
   "message": "Нет комнат где идет игра"
}
```

## Посмотреть за игрой других 

***
**Request**

```json
{
   "command": "connectForView"
}
```

**Response**
```json
{
   "status": "success",
}
```

**Response**
```json
{
   "status": "fail",
   "message": "Комната недоступна"
}
```


## Создать новую комнату
***
**Request**

```json
{
   "command": "createRoom"
}
```

**Response**
```json
{
   "status": "success",
   "roomId": "id"
}
```

## Подключение к комнате
***
**Request**

```json
{
   "command": "connectToRoom",
   "roomId": "id"
}
```

**Response**
```json
{
   "status": "success"
}
```
**Response**
```json
{
   "status": "fail"
   "message": "Данная комната уже занята, обновите список"
}
```
**Response**
```json
{
   "status": "fail"
   "message": "Данная комната удалена, обновите список"
}
```
## Отключение от комнаты
***
**Request**

```json
{
   "command": "leaveRoom"
}
```

**Response**
```json
{
   "status": "success"
}
```


