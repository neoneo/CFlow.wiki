CFlow is a lightweight ColdFusion framework, intended for small websites and large web applications alike. Like most other frameworks, it facilitates web application development using the Model-View-Controller pattern. Yes, there are many frameworks out there, so there must have been [reasons](http://neoneo.nl/) why CFlow was developed.

Strong points:

* No need to have application.cfc extend a framework cfc, no use of public scopes: CFlow plays cool with existing code bases and other frameworks.
* No instructions about what your url's should look like. Whether you rewrite them or not, CFlow doesn't care.
* Conventions-based if you want to, elaborate configuration if you need to.
* Configuration can be done programmatically, you don't have to use the provided XML dialect. If you want, you roll your own configuration format.
* Additional 'phases' in request handling: start, before, after and end.
* Debug information that really provides insight in what is happening in your app.
* Simple object hierarchy. Check out the code!

Weak points:  
CFlow's event mechanism allows you (forces you even) to keep things separate (loose coupling). However, if you have many events, it's harder to keep the overview. Use the debug information to see what happens!  
CFlow is a new framework. Any feedback is greatly appreciated.