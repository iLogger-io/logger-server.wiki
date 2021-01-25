### Client token
```json
{
  "topic": "client_token",
  "payload": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MiwiZW1haWwiOiJsaUBvbGxpLWFpLmNvbSIsImV4cCI6MTYxNTkwNTk1Mi40NjEsImlhdCI6MTYxMDcyMTk1Mn0.s0GNJKyBfXy41Qm-XBopcsgg1p8vlAyNFJtgzu-xkek"
  }
}
``` 
### Register client
```json
{
  "topic": "register_client",
  "payload": {
    "clientid": "NUx9oC139rnCnLP2D+y85EpDW0PYZBQpORcZ0ZHdQk3aoM0LIM6AGVtJHGmtobmp"
  }
}
```
### Push log from client
```json
{
  "topic": "client_log",
  "payload": {
    "data": "message text"
  }
}
```