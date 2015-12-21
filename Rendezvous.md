If MessageRouter represents a node within a network, then Rendezvous Service represents the **kino** network itself.
Rendezvous is a single well-known endpoint and a single piece of configuration, which should be shared among all nodes of the network. MessageRouters connect to it to share the content of their ExternalRoutingTables and to learn the ones from others. In other words, connecting to the same Rendezvous service means being in the same network.

Following are the responsibilities of the Rendezvous service:
 * broadcast message routes changes, i.e. registration of new routes, unregistration of invalid routes
 * broadcast *Ping* message used for health monitoring
 * broadcast *Pong* responses from the connected nodes

 Design Considerations
 ---------------------------------------------------
One of the [Gossip protocols](https://en.wikipedia.org/wiki/Gossip_protocol) could be used for both heartbeating and message routes information sharing.
Nevertheless, it is more complicated and difficult to implement in a reliably way. **Currently**, the decision was made in favor of a central well-known registration and heartbeating service.
Rendezvous service is installed on the cluster of the servers, where the *leader* is elected based on the [consensus](http://www.xtreemfs.org/publications/flease_paper_ipdps.pdf).
At any point in time only the leader can send messages to other members of the network.