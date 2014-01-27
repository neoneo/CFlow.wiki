If you want your urls to look different from the framework default, there are two ways to go about that. The easiest one is to call `handleEvent()` on the `Context` from within Application.cfc, instead of `handleRequest()`. While this will work, it is not very flexible if you need to change the way your urls look later on. To this end, the `RequestStrategy` is introduced.

`RequestStrategy` is an interface that defines the following methods:

* collectParameters(): this method is invoked by `Context` when it starts the request cycle. This method should return a struct with the parameters that you want available on the event object. Specifically, the context looks for the keys target (string) and event (string) in that struct. That tells the context which event to dispatch to start handling the request.
* writeUrl(required string target, required string event, struct parameters): outputs a url. This method is made available in views, so this allows you to change the `RequestStrategy` at any time without affecting your current code, as long as you use this method everywhere.

Your own request strategy implementation becomes active when you call:

    application.context.setRequestStrategy(requestStrategy);

By default, the framework provides a strategy (`DefaultRequestStrategy`) that does the following:

* collectParameters merges the url and form scope. Variables in the url scope take precedence.
* writeUrl outputs urls of the form: index.cfm?target=[target]&event=[event] followed by the parameters, if any.

A second request strategy implementation is the `PathInfoRequestStrategy`, which picks up the target and event from the `path_info` variable. The last part of the path is the event, all that precedes is the target. For example, in '/users/stuff/list', 'list' will be the event, and 'users/stuff' will be the target. Notice that the target has no leading slash (otherwise this slash would be needed for all targets).

Additionally, this request strategy supports [REST](../wiki/REST).