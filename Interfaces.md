mdw has an HTTP API, and a Websocket API. The Websocket API permits subscriptions to
events of interest, for instance, key block, micro block or transaction generation, or a
subscription to any type of object in the blockchain. In particular, the WebSocket API is
intended for use cases such as
- looking for queries to an Oracle, possibly in order to generate responses
- being notified of calls to a contract
- finding payments to, or from an account of interest
The HTTP REST API complements the node API and allows more expensive queries than
the node itself supports.