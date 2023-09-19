# REGISTRATION

## Request

```json
{
   "command": "REGISTRATION_BOT_FARM",
   "nickname": "botName"
}
```

## Response

```json
{
   "status": "success",
   "message": "you was connected to bot *botName*"
}
```

# GET MOVE

## Request

```json
{
   "command": "WHERE_I_CAN_GO_REQUEST",
   "nickname": "botName"
}
```

## Response

```json
{
   "status": "success",
   "message": "get your move:",
   "move": "move"
}
```

## Response

```json
{
   "status": "success",
   "message": "wait, bot is busy",
   "move": "move"
}
```