CFlow starts and ends with a Context instance. This object knows about your settings and what it must do if some event is dispatched. In other words, it provides CFlow with a context.

The object is not expensive to create, but if you use configuration, you'll probably want to include its instantiation in onApplicationStart() in your Application.cfc and store the instance in the Application scope, for example like this:

`application.context = new cflow.request.Context();`

