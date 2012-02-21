CFlow is an elegant, lightweight ColdFusion framework, intended for small websites and large web applications alike. Like most other frameworks, it facilitates web application development using the Model-View-Controller pattern. Yes, there are many frameworks out there, so there must have been [reasons](wiki/Reasons/) why CFlow was developed.

Strong points:

* You attach CFlow to your code, instead of attaching your code to the framework. No need to have application.cfc extend a framework cfc, no use of public scopes: CFlow plays cool with existing code bases and other frameworks.
* No requirements about what your urls should look like. Whether you use SES urls, which parameter names you use, CFlow doesn't really care. It's in your hands.
* Conventions-based if you want to, detailed [configuration](wiki/Configuration) if you need to.
* Programmatic configuration from the ground up, you don't have to use the provided XML dialect. If you want, you roll your own configuration format.
* Additional 'phases' in request handling: start, before, after and end.
* [Debug information](wiki/Debugging) that really provides insight in what is happening in your app.
* Straightforward object model. Check out the code!

Of course, all things have their weaker points:
  
* CFlow's event mechanism allows you (forces you even) to keep things separate (loose coupling). However, if you have many events, especially if events dispatch events, keeping an overview becomes harder. You have to design your configuration carefully, and test individual parts separately, before moving on to combine events. Follow [best practices](wiki/Best-practices) and use the [debug information](wiki/Debugging) facility.
* No big real world applications have been built with CFlow yet.

CFlow is a new framework. Any feedback is greatly appreciated.

# Getting started
[Download](downloads) and [install](wiki/installation) CFlow.  
Start by reading about [events and tasks](wiki/Events-and-tasks). This should give you a good idea of how things work out of the box. Then check out [controllers](wiki/Controllers) and [views](wiki/Views), to learn about the building blocks. When you're ready, proceed to [configuration](wiki/Configuration), which will tell you how to wire things together. Don't forget to read about [debugging](wiki/Debugging) and [best practices](wiki/Best-practices).

The following pages are provided for reference. If you want to know more, just check out the code itself.

* [The `Context` object](../wiki/Context-object)
* [The `Event` object](../wiki/Event-object)
* [The `Response` object](../wiki/Response-object)

Or just view [all available pages](../wiki/_pages).