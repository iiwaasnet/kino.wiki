Declaration
--------------------------------

Payload in **kino** is transferred wrapped into a message. Declaring a message actually means creating a class derived from *Payload*:
```csharp
 
public class MyMessage : Payload
{
    private static readonly byte[] MessageIdentity = "MYNAMESPACE.MYMESSAGE".GetBytes();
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

Distribution pattern
------------------------------------------

Messages can be sent as unicast or broadcast. In first case, message is forwarded only to the first found actor, which is able to process it.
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

[[Actors|Actors]]