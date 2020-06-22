In the shared class library project (or in any source folder both the server and the client can access) define the interfaces containing the methods which are available on the server (see example [`IDemoServerRpc`](https://github.com/Xenoage/RpcLib/tree/master/Demos/SimpleDemo/DemoShared/Rpc/IDemoServerRpc.cs)) and on the client (see example [`IDemoClientRpc`](https://github.com/Xenoage/RpcLib/tree/master/Demos/SimpleDemo/DemoShared/Rpc/IDemoClientRpc.cs)). It is also possible to distribute the functions over several interfaces/classes and use the implementations both server-side and client-side, as demonstrated with the example [`ICalcRpc`](https://github.com/Xenoage/RpcLib/tree/master/Demos/SimpleDemo/DemoShared/Rpc/ICalcRpc.cs).
   * All methods must return a `Task` or a `Task<T>`, because they are called asynchronously.
   * Both the return type (if any) and the parameters (if any) must be (de)serializable to/from JSON. Internally, we use the Newtonsoft.JSON library for (de)serialization. 

There are more options to configure the calling of the methods, e.g. setting the timeout or automatic retry.

Proceed with implementing the client side.