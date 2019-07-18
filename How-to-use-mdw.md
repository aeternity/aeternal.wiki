The middleware is a layer over the node and as such presents the node behind it more or
less as-is, with the exception of some node endpoints which it proxies. mdw attempts to give
a coherent view of the node--for instance, when it is still loading blocks from the database it
will report its current generation as the highest in the database, rather than the highest the
node reports. And whilst catching up, mdw will report via the WebSocket interface all objects
loaded in. In this way, one can use the notifications semi-asynchronously.