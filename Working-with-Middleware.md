**← [[Custom Transports|Custom-Transports]]** | **[[Listeners & Handlers|Listeners-&-Handlers]] →**

***

Middleware (intermediaries) in Messenger are components that process messages before and/or after basic actions, forming a call chain (pipeline) inside the message bus. Intermediaries can be used to perform cross-sectional tasks: logging, validation, authorization, metrics, etc. applied to each message.

Each message bus has its own middleware chain. By default, Messenger automatically adds three key middleware to the end of each bus chain (in the specified order):

1. **AddBusNameMiddleware**: Marks the message with the brand name of the tire. This middleware adds a `BusNameStamp` to the message with the name of the current bus, if there is no such brand yet. This helps you keep track of which bus the message went through.

2. **SendMessageMiddleware**: Responsible for sending the message to the appropriate transport. This middleware checks if the message contains the `ReceivedStamp` stamp (meaning that the message came from a transport). If the message is new (locally Dispatched), `SendMessageMiddleware` determines by routing which transports it needs to be sent to (there may be several of them), generates the `SendMessageToTransportsEvent` event (which your listeners can listen to), sends the message to each specified transport via the `Send` method and adds the `SentStamp` brand for each successful departure. After that, control is transferred to the next link in the chain. If the message already has a `ReceivedStamp` (i.e. we received it from the broker), this middleware does not send anything and immediately calls the next handler, allowing us to proceed to local message processing.

3. **HandleMessageMiddleware**: invokes custom handlers. This middleware checks if the message contains a `SentStamp` stamp (a sign that it has already been sent to an external transport). If yes, it means that this message was intended to be sent outside and it does not need to be processed locally (middleware will return successfully, ending the chain on this). If there is no `SentStamp` marker (for example, the message came from a broker or an `in-memory` transport is used), then middleware finds all registered handlers for the type of this message and calls each one in turn. Typical behavior: If no handler is found, a warning is issued and an error is returned. Each handler is called and can return either `error` or (if the method returns two values) `result and error`. Messenger ignores the returned result from the point of view of business logic, but saves it: after successful execution of the handler, a `HandledStamp` stamp is added with information about which handler was executed and what the result is (if any). If any handler returns an error, the chain is interrupted: the error is logged, and `HandleMessageMiddleware` returns an error without calling subsequent handlers. Thus, with multiple handlers per message, they are executed sequentially in the order of registration, and a failure in one will prevent the execution of the following.

You can add your own middleware to the chain to extend the processing logic. For this:

* **Implement middleware.** The `api.Middleware` interface assumes the `Handle(ctx context.Context, env Envelope, next NextFunc) (Envelope, error)`. Your middleware code should call `next(ctx, env)` to transfer control further down the chain (unless you want to interrupt processing). You can modify the message (for example, add a `stamp`) before or after calling the next handler, or decide not to call next at all (for example, to filter/block the message).

* Example: let's create the simplest logging middleware that writes information about the message to the log:

```go
type LoggerMiddleware struct{}

func (m *LoggerMiddleware) Handle(ctx context.Context, env api.Envelope, next api.NextFunc) (api.Envelope, error) {
    fmt.Printf("[LoggerMiddleware] processing message of type %T\n", env.Message())
    // call the following middleware/handler
    envOut, err := next(ctx, env)
    if err != nil {
        fmt.Printf("[LoggerMiddleware] error handling message: %v\n", err)
    } else {
        fmt.Printf("[LoggerMiddleware] finished processing message of type %T\n", env.Message())
    }
    return envOut, err
}
```

This middleware outputs a message before and after processing by the rest of the chain components.

* **Register middleware.** In order for Messenger to know about your middleware, you need to register it in the builder before building it. The `RegisterMiddleware(name string, mw Middleware)` method is used for this. For example:

```go
b := builder.NewBuilder(cfg, log)
b.RegisterMiddleware("logger", &LoggerMiddleware{})
```

Here, `logger` is the name under which middleware will be available. This is the name you use in the YAML configuration to bind to a specific bus (see the buses section above). In our example, if middleware: ["logger"] is specified in the configuration of the `default` bus, then when building `Build()`, the builder will find the registered LoggerMiddleware by name and include it in the chain for the bus.

* **The order of middleware execution.** Middleware from the configuration is executed before the built-in ones (`AddBusName`, `SendMessage`, `handleMessage`). The order specified in YAML is preserved during registration. Once all your middleware is working, control will switch to `AddBusName' → `SendMessage` → `handleMessage'. Remember that `AddBusName` is always the first of the built-in ones, so your first middleware in the list will be executed after adding BusNameStamp. In most cases, the order is not critical, but it is important to understand, for example, that the logger as above will log the event before the actual sending/processing of the message, and the second output after full processing (including delivery and execution of handlers).

* **Selective middleware usage.** To ensure middleware is applied only to specific messages, you can inspect the type or content of env.Message() within the Handle method and choose whether to invoke next or return the result right away. Additionally, if you wish to halt further processing (e.g., for a filter), you can omit calling next and simply return nil, nil (or nil, err to signal an error). Returning nil without calling next will prevent subsequent middleware and handlers from processing the message, effectively "consuming" it.

Messenger does not provide ready-made middleware except for the built-in system ones, so developers are free to implement the intermediaries they need. The above `LoggerMiddleware' is a typical template. Other examples are middleware data validation (returns an error if the message fails verification), middleware deduplication, middleware runtime measurements, etc. By registering them and specifying them in the configuration, you can flexibly customize the behavior of each bus to your requirements.

***

**← [[Custom Transports|Custom-Transports]]** | **[[Listeners & Handlers|Listeners-&-Handlers]] →**