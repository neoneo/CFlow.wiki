CFlow is a lightweight ColdFusion framework, intended for small websites and large web applications alike. Like most other frameworks, it facilitates web application development using the Model-View-Controller pattern. Yes, there are many frameworks out there, so there must have been [reasons](wiki/Reasons/) why CFlow was developed.

Strong points:

* You attach CFlow to your code, instead of attaching your code to the framework. No need to have application.cfc extend a framework cfc, no use of public scopes: CFlow plays cool with existing code bases and other frameworks.
* No requirements about what your url's should look like. Whether you use SES urls, which parameter names you use, CFlow doesn't really care. It's in your hands.
* Conventions-based if you want to, elaborate configuration if you need to.
* Programmatic configuration from the ground up, you don't have to use the provided XML dialect. If you want, you roll your own configuration format.
* Additional 'phases' in request handling: start, before, after and end.
* Debug information that really provides insight in what is happening in your app.
* Straightforward object model. Check out the code!

Of course, all things have their weaker points:
  
* CFlow's event mechanism allows you (forces you even) to keep things separate (loose coupling). However, if you have many events, especially if events dispatch events, keeping an overview becomes harder. You have to design your configuration carefully, and test individual parts separately, before moving on to combine events.
* No big real world applications have been built with CFlow yet.

CFlow is a new framework. Any feedback is greatly appreciated.