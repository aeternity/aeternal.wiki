# Installation, or not.
mdw is written in the Rust language and is relatively straightforward to install. We, the
æternity team host instances for both mainnet and testnet, which you’re welcome to use. We
do understand though that our users may not want to trust us, in which case you’ll be
wanting to run your own instance. You can start off by priming with our database--we expose
a read-only replica of the PostgreSQL database which we also expose. You may verify this
backup using the method described in the ‘verification’ section, below.
The installation instructions are in the [README.md](https://github.com/aeternity/aepp-middleware/blob/develop/README.md) file on the Github repository for the
project.

# Interfaces
mdw has an HTTP API, and a Websocket API. The Websocket API permits subscriptions to
events of interest, for instance key block, micro block or transaction generation, or a
subscription to any type of object in the block chain. In particular the Websocket API is
intended for use cases such as
- looking for queries to an Oracle, possibly in order to generate responses
- being notified of calls to a contract
- finding payments to, or from an account of interest
The HTTP REST API complements the node API and allows more expensive queries than
the node itself supports.