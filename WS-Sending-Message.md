### Send websocket unique ID
```json
{
  "topic": "ws_id",
  "payload": {
    "ws_id": "ee6ae859-c041-48f1-825a-066b2b51e236"
  }
}
```

### Push log to browser
```json
{
  "topic": "pushlog",
  "payload": {
    "ClientId": "066770da-288e-4d41-be65-72acdbce561b",
    "logId": "6016717a5b655f09d01aaf46"
  }
}
```

### Push notification to browser
```json
{
  "topic": "push_notification",
  "payload": {
    "ClientId": "066770da-288e-4d41-be65-72acdbce561b",
    "messages": {
      "msg": "Register client successfully",
      "type": 0
    }
  }
}
```