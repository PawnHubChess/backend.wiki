WebSocket: `wss://chess-backend-z5zcxlf3rq-ew.a.run.app/`

To connect two clients (host and attendee):

1. To determine the host, send 
    ```json
    {"type": "connect-host"}
    ```

2. From the other client: Using the returned hostId, request to connect the attendee
    ```json
    {
      "type": "connect-attendee", 
      "host": "$HOST",
      "code": "$CODE"
    }
    ```

3. From the host, verify the provided code
    ```json
    {
      "type": "accept-attendee-request", 
      "clientId": "$CLIENT",
    }
    ```
    Alternatively, you can decline the request
    ```json
    {
      "type": "decline-attendee-request", 
      "clientId": "$CLIENT",
    }
    ```