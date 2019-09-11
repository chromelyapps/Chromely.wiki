- [Launching the DevTool](#launch)
- [Setting debug mode](#setupDebugMode)
- [Registering a new handler](#registerHandler)
- [Screenshots](#screenshots)

<a name="launch"/>

## Launching the DevTool

The default ContextMenu handler lets you launch the DevTool if you are in debug mode. However this is customizable. You can either permanently set the mode to debug or register a new context menu handler.

<a name="setupDebugMode"/>

## Setting debug mode

````csharp
ChromelyConfiguration config = ChromelyConfiguration
                              .Create()
                              .WithDebuggingMode(true)
                              //...
CefGlueSchemeHandlerFactory());
````
<a name="registerHandler"/>

## Registering a new handler

Both CefSharp and CefGlue come with few default handlers like [CefSharpContextMenuHandler](https://github.com/mattkol/Chromely/blob/master/src/Chromely.CefSharp.Winapi/Browser/Handlers/CefSharpContextMenuHandler.cs) for CefSharp, [CefGlueContextMenuHandler](https://github.com/mattkol/Chromely/blob/master/src/Chromely.CefGlue/Browser/Handlers/CefGlueContextMenuHandler.cs) for CefGllue. These handlers can be replaced with custom handlers and new one can be added. This is done via registering custom handling using RegisterCustomHandler.

This will require setting:
- Key  - that can be found at - [CefHandlerKey](https://github.com/mattkol/Chromely/blob/master/src/Chromely.Core/Helpers/CefHandlerKey.cs).
- The value to be set. This has to be valid handler class. It **MUST** inherit from CefSharp, CefGlue provided handler base classes or interfaces.

To register a new ContextMenu handler you do the following:

````csharp
ChromelyConfiguration config = ChromelyConfiguration
                              .Create()
                              //...
                             .RegisterCustomHandler(CefHandlerKey.ContextMenuHandler, typeof(CustomContextMenuHandler));
                              //...
````

<a name="screenshots"/>

## Screenshots

![image](https://user-images.githubusercontent.com/18384207/48522205-629e7100-e83d-11e8-8946-edf3307a314b.png)

![image](https://user-images.githubusercontent.com/18384207/48522224-73e77d80-e83d-11e8-91b3-bbf02d0008d5.png)
