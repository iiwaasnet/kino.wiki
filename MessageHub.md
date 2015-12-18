MessageHub is an entry point for a message into a **kino** network. You can use it for sending one way messages like this:
```csharp
IPayload payload = message.GetPayload<MyMessage>();
IMessage message = Message.CreateFlowStartMessage(payload);

// Get reference to an instance of the MessageHub, use your favorite DI library, etc.
IMessagHub messageHub = CreateMessageHub();
messageHub.SendOneWay(message);
```

This is a simple case, when we are not expecting any result back.

Nevertheless, complex functionality may require interaction between many actors. These actors will send and receive different messages, executing the *message flow* defined by the logic of your application. Depending on the outcome of the message flow, i.e. failed, succeeded, etc., we might receive different message types representing the result, or *return value* of the flow. If you are interested in getting the result message, you can specify a **CallbackPoint** of the message flow like this:

```csharp
IMessage request = Message.CreateFlowStartMessage(new StartMessage());
ICallbackPoint callbackPoint = CallbackPoint.Create<ResultMessage>();
```

In the code above, message flow starts with StartMessage. The result of the flow is represented by ResultMessage, which sent as a final step by some actor.
Defining the callback point with ResultMessage, we tell framework to send this message back to the caller:

```csharp
IMessage request = Message.CreateFlowStartMessage(new StartMessage());
ICallbackPoint callbackPoint = CallbackPoint.Create<ResultMessage>();

// Get reference to an instance of the MessageHub, use your favorite DI library, etc.
IMessagHub messageHub = CreateMessageHub();

using(IPromise promise = messageHub.EnqueueRequest(request, callbackPoint))
{
    if(promise.GetResponse().Wait(timeout))
    {
        ResultMessage result = promise.GetResponse().Result.GetPayload<ResultMessage>();
        ///
    }
}
```

If we would like to get the response back, we pass initial message and callback point to *EnqueueRequest()* method of MessageHub instance.
*EnqueueRequest()* method returns reference to the IPromise object, which later will be resolved to the value of the callback message. Do not forget to dispose the promise object afterwards.

[[MessageRouter|MessageRouter]]