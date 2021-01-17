### Handshake flow:

* Step 1:
Client create connection to server

* Step 2:
Server generate a uuid for above connection

* Step 3:
Client send access-token to server with message:
```json
{
  "topic": "client_token",
  "payload": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MiwiZW1haWwiOiJsaUBvbGxpLWFpLmNvbSIsImV4cCI6MTYxNTkwNTk1Mi40NjEsImlhdCI6MTYxMDcyMTk1Mn0.s0GNJKyBfXy41Qm-XBopcsgg1p8vlAyNFJtgzu-xkek"
  }
}
``` 