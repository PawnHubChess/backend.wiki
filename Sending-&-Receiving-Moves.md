# Sending & Receiving Moves: WIP

## Send a move: `send-move`
To send a move, simply provide the field from which a piece is being moved and where to.
```json
{
  "type": "send-move",
  "from": "A2",
  "to": "A4"
}
```

## Send-Move Response
The server will reply with whether the move has been accepted and relayed or not.
```json
{
  "type": "accept-move",
  "from": "A2",
  "to": "A4"
}
```
```json
{
  "type": "reject-move",
  "from": "A2",
  "to": "A4"
}
```