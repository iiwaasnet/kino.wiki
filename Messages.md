Declaration
--------------------------------

Payload in **kino** is transferred wrapped into a message. Declaring a message actually means creating a class derived from *Payload*:
```csharp
 
public class MyMessage : Payload
{
    private static readonly byte[] MessageIdentity = "NAMESPACE.MYMESSAGE".GetBytes();
    private static readonly byte[] MessageVersion = "1.0".GetBytes();
 

    // Here comes declaration of message properties

    public override byte[] Version => MessageVersion;
    public override byte[] Identity => MessageIdentity;
}
```
*Identity* and *Version* properties are used to route a message to corresponding actor. Because all messages are globally 
visible to all nodes of the **kino** network, it is a good practice to prefix message Identity with namespace for logical grouping.

Default message serializer is [protobuf-net](https://github.com/mgravell/protobuf-net). Nevertheless, it is possible to define a different serializer
for a message by injecting it via constructor overload:

```csharp
public abstract class Payload : IPayload
{
    private static readonly IMessageSerializer DefaultSerializer = new ProtobufMessageSerializer();
    private readonly IMessageSerializer messageSerializer;

    protected Payload(IMessageSerializer messageSerializer)
    {
        this.messageSerializer = messageSerializer;
    }

    protected Payload()
    {
        messageSerializer = DefaultSerializer;
    }

    public virtual T Deserialize<T>(byte[] content)
        => messageSerializer.Deserialize<T>(content);

    public virtual byte[] Serialize()
        => messageSerializer.Serialize(this);
}
```

Distribution patterns
------------------------------------------

Messages can be sent as *unicast*, *broadcast* or *directly* to a specific node (MessageRouter).

In first case, message is forwarded only to the first found actor, which is able to process it.

In case of broadcasting, message is sent to all actors, registered within the network:

```csharp
IPayload payload = new MyMessage();
IMessage message = Message.Create(payload, DistributionPattern.Broadcast);
```
If message is created as the first (start) message of the *flow*, a new unique **CorrelationId** will be assigned to it:

```csharp
IMessage message = Message.CreateFlowStartMessage(new MyMessage());
```
Every other message, which will be created during the flow, will automatically get the same CorrelationId assigned. This is the responsibility of the framework.


You can as well send a message to the specific node, i.e. MessageRouter. 
Let's assume you've got the SocketIdentifier of the target node and assigned it to *receiverIdentity* variable
(for instance, by analyzing the *KnownMessageRoutesMessage* received as a response to *RequestKnownMessageRoutesMessage*).
Then the code which accomplishes the task may look like this:

```csharp
IMessage message = Message.CreateFlowStartMessage(new MyMessage());
message.SetReceiverNode(receiverIdentity);
// Now, send the message
```

In this case sender's **ExternalRoutingTable** will be looked up by the value, stored in *receiverIdentity*. If it appears, that the receiver is either not registered or
is not able to process the message, no further routing attempts will be done and the message will not be sent.

Accessing the payload
---------------------------------------

In most cases you can simple call *GetPayload()*  method of the message instance:

```csharp
MyMessage payload = message.GetPayload<MyMessage>();
```
Or, if you are not sure about exact message type you received, you can check it first comparing Identity and Version properties:

```csharp
MessageIdentifier messageIdentifier = MessageIdentifier.Create<MyMessage>();
if(Unsafe.Equals(messageIdentifier.Identity, message.Identity 
    && Unsafe.Equals(messageIdentifier.Version, messageVersion)))
{
    MyMessage payload = message.GetPayload<MyMessage>();
}

```

Message Wire Format
-----------------------------------------------
    FRAME				CONTENT							        DESCRIPTION
    (of n total frames)	
    =====================================================================================
    0					Receiver socket ID				        Identity of the receiving socket
    1					[0]                                     Empty frame
    ..
                        .... more ......
                        ROUTER URI
                        ROUTER ID                               Message routing
    ..
                        .... more ......
                        Callback Version
                        Callback Message ID                     Callbacks
    ..
    n-17                Receiver Node ID                        MessageRouter Socket Identity to which the message should be routed
    n-16                Message Hops                            Number of times a Message was sent away to another node
    n-15				Message Routing Entries Count           Number of message route entries
                                                                    Own Socket Identities and URIs added by every MessageRouter, forwarding the message
                                                                    Each entry takes 2 frames: 1 - URI, 2 - socket ID
    n-14				Routing Start Frame Offset              Offset of the first message route frame
    n-13                TraceOptions                            Type of tracing to record for the message
    n-12				Version							        Message Version
    n-11			    Message ID						        Message Identifier
    n-10				Receiver ID						        Socket Identity of the receiver of the message. Empty frame, for the non-specific receiver
    n-9                 Distribution pattern			        One of the following distribution patterns {Unicast, Broadcast}
    n-8					Correlation ID					        Unique identifier, copied onto all messages, spawned within the same flow, from the initial one
    n-7                 Callback Entries Count                  Number of callback entries:
                                                                    Frames: 1 - Callback Message Identifier, 2 - Callback Version
    n-6                 Callback Start Frame Offset             Offset of the first callback messages frames
    n-5					Callback Receiver ID			        Value from this field will be copied to Receiver Identity when 
                                                                    Message Identifier becomes equal to Callback Message Identifier
    n-4					TTL								        Message Time-to-Live in msec.
    n-3                 Wire Format Version                     Version of the message wire format
    n-2					[0]                                     Empty frame
    n-1					Body							        Message content
[[Actors|Actors]]