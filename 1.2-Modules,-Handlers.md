### 1.2 Modules, Handlers

***
### Practice: modules vs. handlers

Examples:
* (?) module for evaluating timing delta of request-to-response execution;
* Adding image watermark for each requested image: modules or handlers?

### TODO

***

* Modules:
     * IHttpModule;
     * services to handlers;
     * **module events** are standard C# events that are triggered to share data or coordinate activities between modules.
* Handlers:
    * IHttpHandler;
    * There are handlers for the MVC, SignalR, Web.API;
    * MVC framework uses a handler to manage the process of selecting and invoking an action method and rendering a view.
* Module to handler:
    * Modules can provide services to handlers by assigning data values to the context objects;
    * Example: A module can also pass arbitrary data to the handler using the HttpContext.Items property;
    * Handler factory.