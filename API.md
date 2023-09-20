## Registration
***
**Request**

```json
{
   "command": "REGISTRATION",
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
   "message": "user with this nickname already registrated" , "incorrect username"
}
```

## Authorization

***
**Request**

```json
{
   "command": "AUTHORIZATION",
   "nickname": "user"
}
```

**Response**
```json
{
   "status": "success"
   "message": "You have successfully logged in"
}
```

```json
{
   "status": "fail"
   "message": "You are already logged in" "You are not registered"
}
```

##  Make move

***
**Request**

```json
{
   "command": "MAKEMOVE"
   "row": "row",
   "col" : "col"
}
```

**Response**
```json
{
   "status": "success",
   "board": "board",
   "availidleMoves": "availibleMoves"
}
```

**Response**
```json
{
   "status": "success",
   "message": "gameOverMessage"
}
```

**Response**
```json
{
   "status": "fail",
   "message": "not your turn", "wrong move"
}
```

## Start game

***
**Request**

```json
{
   "command": "STARTGAME"
}
```

**Response**
```json
{
   "status": "success",
   "message": "game started",
   "color": "color"
}
```

## Surrender

***
**Request**

```json
{
   "command": "Surrender"
}
```

**Response**
```json
{
   "status": "success",
   "message": "Surrender string"
}
```

## Create new room
***
**Request**

```json
{
   "command": "CREATEROOM"
}
```

**Response**
```json
{
   "status": "success",
   "roomId": "id",
   "message": "Room was successfully registered"
}
```

## Connet to room
***
**Request**

```json
{
   "command": "CONNECTTOROOM",
   "roomId": "id"
}
```

**Response**
```json
{
   "status": "success",
   "message": "Connected to room as BlackPlayer", "White player connected", "Connected to room as WhitePlayer"
}
```

**Response**
```json
{
   "status": "fail"
   "message": "Room with ID " + roomId + " not found", 
              "Room with ID " + roomId + " is already occupied",
              "you are not logged in"
}
```

## Leave room
***
**Request**

```json
{
   "command": "LEAVEROOM"
}
```

**Response**
```json
{
   "status": "success",
   "message": "you successfully get out"
}
```


