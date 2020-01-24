***

Chromely makes it very easy to enable [Chrome's DevTools](https://developers.google.com/web/tools/chrome-devtools/). The only thing you will need to do is enable Chromely's debugging mode.
 
*To enable the debugging mode, you can configure it either in config file or via C# code.*

- Using config file
````json
{
  "debuggingMode": true,
}
````

- Using C# code
````csharp
public class DefaultConfiguration : IChromelyConfiguration
{
   public DefaultConfiguration()
   {
      DebuggingMode = true;
   }
}
````

You will now be able to open the DevTools ContextMenu by right-clicking within your Chromely app.

![](assets/images/debugging-devtools-menu.png)

Clicking on 'Show DevTools' reveals the DevTools Window.

![](assets/images/debugging-devtools.png)
