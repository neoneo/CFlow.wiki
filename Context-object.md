Within CFlow, the `Context` object stores all information about events and makes object instances, such as controllers, available to executing tasks.

All object instances, except `Event` and `Response` instances are 'static', and thus cached by `Context`. These static objects therefore live as long as the `Context` object lives. Usually, you would create an instance of `Context` in `onApplicationStart()`, but basically it's up to you how you handle `Context` instances.

`Context` exposes the following methods:

## Response handleRequest()
This is a default request handling implementation, that gathers variables in the `url` and `form` scopes, and dispatches the corresponding event. If there are `target` and `event` variables present in those scopes, then those variables define the event target and type. If they are not present, which happens for instance with the initial request to your application, the default target and default event are used. You can set these using `setDefaultTarget()` and `setDefaultEvent()`.  
The method returns the `Response` object that contains all generated content.

## Response handleEvent(required string, required string, optional struct)
This method starts the event handling routine. Use this method if `handleRequest()` doesn't suit your needs.

Arguments:

1. The target (string)
1. The event type (string)
1. Data that is available to the event (struct)

The method returns the `Response` object that contains all generated content.

## register(required Task, required string, required string, optional string)
Registers a `Task` to be executed for a given target and event, during a given phase. Use this method if you don't want to configure using the default XML dialect.

Arguments:

1. The `Task` to be executed
1. The phase: 'start', 'before', 'after', 'end', or 'event'  
1. The target
1. The event type: only required for tasks in the 'event' phase


## setDefaultTarget(required string)
Sets the default target, used if no target is set explicitly.

## setDefaultEvent(required string)
Sets the default event type, used if no event type is set explicitly.

## setImplicitTasks(required boolean)
Sets whether to use CFlow conventions if an event is dispatched that is not defined. If false, and such an event is dispatched, nothing happens. Otherwise, when true, two `Task`s are created that are then executed.