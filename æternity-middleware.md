# Introduction
The middleware, mdw, is a server process which sits in front of the æternity node (‘node’),
performing various functions
- caching often-used results from the node, and returning them more quickly than the
node can
- returning results, usually aggregated, which the node cannot.
When starting up, mdw queries the node in order to acquire a representation of the
blockchain, which it stores in a SQL database. While storing these data mdw also makes
other queries and stores extra data, for example
- for contract calls, mdw decodes the arguments and return value, when possible
- for oracle creation, mdw calculates the oracle id and stores that, in order that it can
list oracles, and associate them with their requests and responses.
- mdw keeps a list of registered names and their expiration heights and will do a
reverse lookup to complement the forward lookup which the node supports.
In general, when we find a useful query which is not supported by the node, we attempt to
implement it. And you can use SQL queries to make up the rest.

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