
- [Register an URL Scheme](#register-url-scheme)
- [Add a Command Method](#add-command-methode)
- [Create a JavaScript request](#create-javascript-request)
***

Commands are fire-and-forget JavaScript requests that are sent from the Renderer and processed by the Browser. As you might already have guessed, no response is returned to the Renderer.

A command must be registered and requires a URL scheme registarion and a related action method. 

<a name="configuring-network">

## Configuring Network Scheme/Request Endpoint

The configuration of an IPC workflow involves:

1. Create a Controller class
2. **Register an Command method in the Controller class\***
3. Register the Controller class
4. **Register a scheme (http, custom, etc)\***
5. **Create a JavaScript request in the Renderer html\***

**[*] We are only covering these parts of the workflow, to get the full picture please look at the [Networking Introduction](networking-introduction)**


<a name="add-command-methode">

### 2. Add a Command method
Command methods can be added to Controller class in 2 ways.

- Constructor type
````csharp
public DemoController()
{
	RegisterCommand("/democontroller/exitprogram", ShowDevTools);
}

public void ExitProgram()
{
}
````

- Attribute decorated type
````csharp
 [Command(Route = "/democontroller/exitprogram")]
public void ExitProgram()
{
}
````

<a name="register-url-scheme">

### 4. Register an URL Scheme

*You can register a command scheme either in config file or via C# code.*

- Using config file
````json
"urlSchemes": [
    {
      "name": "default-command-http",
      "baseUrl": "",
      "scheme": "http",
      "host": "command.com",
      "urlSchemeType": "command",
      "baseUrlStrict": false
    }
]
````

- Using C# code
````csharp
public class DefaultConfiguration : IChromelyConfiguration
{
    public DefaultConfiguration()
    {
        UrlSchemes.AddRange(new List<UrlScheme>()
        {
            new UrlScheme("default-command-http", "http", "command.com", string.Empty, UrlSchemeType.Command, false),
        });
        
    }
}
````

For more info on registering a custom scheme please see [Custom Http Registration](https://github.com/chromelyapps/Chromely/wiki/registering-custom-scheme-handlers). 

<a name="create-javascript-request">

### 5. Create a JavaScript request

To trigger an actual request, an event must must be set up in the HTML file.

A sample:
````html
<a href="http://command.com/democontroller/exitprogram">Close App</a>
````