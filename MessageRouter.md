MessageRouter represents a node within a **kino** network. It is a gateway, to which all other **kino** components, ActorsHosts and MessageHubs,
connect to send and receive messages. To allow message exchange between nodes, MessageRouters as well connect to each other.


Connectivity
--------------------------------------

ActorHost, MessageHub, MessageRouter and ClusterMonitor are components, which communicate not by direct method calls (even those within the same process), but rather by message exchange.
**kino** functionality is built around [NetMQ](https://github.com/zeromq/netmq) library as a transport layer for message passing.
NetMQ provides different types of sockets, which might have an **Identity** set to them. This Identity uniquely points to an exact socket within a network and is a key
technical detail for understanding the message routing. So, if we know the socket Identity of a MessageRouter or ActorHost or any other component, we can send a message to it. 


Routing Rules
-------------------------------------

* Unicast message:

        FIND local ActorHost or MessageHub that can handle the message
        IF exists
            send message to it
        ELSE
            FIND remote MessageRouter that can handle the message
            IF exists
                send message to it
            ELSE
                log unhandled message
    
                
* Broadcast message:

        FIND all local ActorHost or MessageHub that can handle the message
        IF exists
            send message to them
        IF broadcast message is sent from local Actor
            FIND all remote MessageRouter that can handle the message
            IF exists
                send message to them
        IF no local ActorHosts AND MessageHubs AND remote MessageRouters exist
            log unhandled message