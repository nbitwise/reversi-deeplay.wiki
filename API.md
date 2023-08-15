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

## GameVsHuman
### room creation

***
**Request**

```json
{
   "command": "createRoom",
}
```

**Response**
```json
{
   "status": "success",
   "roomId": "id"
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


