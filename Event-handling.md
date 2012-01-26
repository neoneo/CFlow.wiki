In CFlow, everything happens within an event. In your configuration, or by convention, there are tasks associated with each event. These tasks are executed in order.

CFlow is inspired in part by Javascript's event mechanism. As in Javascript, an event has a target and a type. In CFlow you can view the target as a category or group of events. The type is the name of the event.  
For instance, there could be a target 'session' that has events 'login', 'logout', etc.

When an event occurs, such as when a request is received, an `Event` object is created and populated. This object is passed from task to task. Tasks can put information on it that is then available to other tasks along the line.

To clarify things more, we'll now walk through the event handling using the framework conventions.

In your Application.cfc, edit `onApplicationStart()`:

    application.context = new cflow.request.Context();
    application.context.setImplicitTasks(true); // enable conventions
    application.context.setControllerMapping("dot.delimited.mapping");
    application.context.setViewMapping("/slash/delimited/mapping");

The `Context` object contains all information that CFlow needs to execute tasks associated with a request. You don't have to create it in `onApplicationStart()` per se, but that is the logical place since only one instance of it is needed for the life of the application.
The call to `setImplicitTasks()` tells CFlow that if an event occurs that is not defined in the configuration, it should create tasks based on the framework convention, described below.  
The calls to `setControllerMapping()` and `setViewMapping()` are optional, but given we're using only conventions, it's advisable to use them in order to control where CFlow is looking for controllers and views, respectively.

In onRequest():

    var response = application.context.handleRequest();
    response.render();

The `handleRequest()` method collects the url and form variables into a struct and puts that on a new `Event` object. It further expects parameters named target and event (present in the url or form scope), for instance /index.cfm?target=session&event=login.

If you don't want any of this, you can also use:

    var response = application.context.handleEvent(targetString, eventString [, dataStruct]);

which allows you to do whatever you want with urls, forms and what have you before you pass it to CFlow.

Finally, `response.render()` outputs the generated content.

## Using conventions
Since we're using conventions, and no configuration is defined, CFlow will now create two tasks for this event: an invoke task that will invoke a method on a controller; and a render task that will render a .cfm template.

Let's suppose that we now have a target 'session' and event type 'login'. In this case, CFlow creates a controller instance of dot.delimited.mapping.session, and invokes the method `login()`. When this method returns, it will include /slash/delimited/mapping/login.cfm, which generates the output.

So, let's create those files:

    component extends="cflow.request.Controller" {
    
        public void function login(required Event event) {
            // dummy code
            arguments.event.loggedin = true;
        }
    
    }

Notice the following:

* The controller extends `cflow.request.Controller`.
* The `login()` method receives an argument `event`, which is the event object used to carry information from task to task. The method returns void.
* You can use this object just like a struct and put extra information on it.

The view could be something like this:

    <cfif properties.loggedin>
        <h1>Welcome</h1>
    <cfelse>
        <h1>Login failed</h1>
    </cfif>

An important thing to notice is that the event object itself is not passed to the view template, only the variables that are put on it during the event handling are available, in the `properties` struct. So a view can never do anything to an event, it has only read access to the data gathered by the controllers. Which is all a view would need.

### Dispatching events

Let's extend the session controller a little bit and allow access based on some condition. If access is denied, then we want something else to happen.

    component extends="cflow.request.Controller" {
    
        public void function login(required Event event) {
            if (!arguments.event.allowAccess) {
                arguments.event.cancel();
                dispatchEvent("loginFailed", arguments.event);
            }
        }

        public void function loginFailed(required Event event) {
            // nothing to do, but CFlow will want to call this method by convention
            // if you use configuration, you won't need to do this
        }
    
    }

To keep things simple, authentication logic has been replaced by an `allowAccess` boolean that's passed on the event object. If access is allowed, the same thing happens as before. If access is not allowed, the method cancels the current event, dispatches another event 'loginFailed',  and exits. As far as this method is concerned, it has done its job and doesn't care what happens next.  

The `cancel()` method stops all subsequent tasks from executing. In this case, that applies to one task: the one that renders the login template.  
Instead, a new event is dispatched, which means different tasks are now executed. The 'loginFailed' event is  interpreted to have the same target as the current event, i.e. 'session'. A new `Event` object is created, all variables available on the current event object are copied to this new object, and tasks are executed. In this case, using conventions, CFlow will invoke the method `loginFailed()` on the controller, followed by rendering the template /slash/delimited/mapping/loginFailed.cfm.  

As you can see, we can now remove the `<cfif>` from the login.cfm template, since it's not up to that template to determine what happened. Using the event mechanism we were able to separate concerns, killing an if statement in the process. Furthermore, we can reuse the `login()` method if we want, for instance for an api that will be developed in the future.

For simple applications, using only conventions is feasible. For more demanding applications, [configuration](../wiki/Configuration) is advisable.