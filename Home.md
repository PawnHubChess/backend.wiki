WebSocket: `wss://api.pawn-hub.de/`

[![image](https://user-images.githubusercontent.com/32238636/199027122-995707d1-7fd7-4f4b-822b-5016acd528ff.png)](https://miro.com/app/board/uXjVPIE1YS4=/)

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
      "clientId": "$CLIENT"
    }
    ```
    Alternatively, you can decline the request
    ```json
    {
      "type": "decline-attendee-request", 
      "clientId": "$CLIENT"
    }
    ```