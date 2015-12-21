If MessageRouter represents a node within a network, then Rendezvous Service represents the **kino** network itself.
Rendezvous is a single well-known endpoint and a single piece of configuration, which should be shared among all nodes of the network. MessageRouters connect to it to share the content of their ExternalRoutingTables and to learn the ones from others. In other words, connecting to the same Rendezvous service means being in the same network.

Following are the responsibilities of the Rendezvous service:
 * broadcast changes in message routes information, i.e. registration of new routes, unregistration of invalid routes
 * broadcast *Ping* message used for health monitoring
 * broadcast *Pong* responses from the connected nodes
