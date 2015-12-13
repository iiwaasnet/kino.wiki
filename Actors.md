Declaration
---------------------
Actors are the main (but not the only) consumers and producers of the messages in **kino**. Actor's implementation class declares one or more methods, each of which is responsible for processing one specific message:

```csharp
public class MyMessageProcessor : Actor
{
    [MessageHandlerDefinition(typeof (MyMessage))]
    private async Task<IActorResult> MyMessageHandler(IMessage message)
    {
        // method body
    }
    
    [MessageHandlerDefinition(typeof (OtherMessage))]
    private Task<IActorResult> OtherMessageHandler(IMessage message)
    {
        // method body
    }
}
```

Registration could be done as well by overriding the following method of the base class:

```csharp
 public  class MyMessageProcessor : Actor
{
     public override IEnumerable<MessageHandlerDefinition> GetInterfaceDefinition()
     {
         // return list of registrations for this actor
     }
}        
```

One Actor class may not have more than one method, that processes specific message type, regardless of whether the message is sent unicast or broadcast.

One of the basic principals in **kino** is that *unicast message* uniquely points to the functionality: if you want
something to be executed, you send a corresponding message. Therefore, it is logical, that any actor, that registered itself as a handler for a specific message, implements the same logic.

Nevertheless, for *broadcast messages* the above mentioned restriction is not a must. For instance, in your network you may have two or more actors handling the same message and having different responsibilities. In this case, message, sent as broadcast, will be forwarded to all those actors and processed accordingly to the logic, implemented in each actor.