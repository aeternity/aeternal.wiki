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
