MessageRouter
-----------------------------------------------------

```csharp
public class RouterConfiguration
{
    // Internal MessageRouter socket address
    public SocketEndpoint RouterAddress { get; set; }

    // External MessageRouter socket address
    public SocketEndpoint ScaleOutAddress { get; set; }

    // Wait time between MessageRouter establishes connection to another node and starts forwarding messages to it
    public TimeSpan ConnectionEstablishWaitTime { get; set; }
}
```

Sample configuration:
```csharp
var routerConfiguration = new RouterConfiguration
                {
                    RouterAddress = new SocketEndpoint(new Uri("inproc://router"), SocketIdentifier.CreateIdentity()),
                    ScaleOutAddress = new SocketEndpoint(new Uri("tcp://192.168.0.2:5201"), SocketIdentifier.CreateIdentity())
                }
```
In most cases, for performance reasons internal socket would connect with INPROC protocol. External socket should connect with TCP protocol to other members of the network.
If ConnectionEstablishWaitTime is not set, then default value of 200 msec will be used.