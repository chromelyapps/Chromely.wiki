# Migration to .NET Core 3 and MacOS Support

[.NET Core 3 is here!](https://devblogs.microsoft.com/dotnet/announcing-net-core-3-0/) and we will be migrating Chromely to support .NET Core 3. 

It is also time to re-evaluate Chromely - see areas of improvements, deprecation, discontinuation. The plan here is to make Chromely leaner and fully cross-platform - natively supporting **Windows**, **Linux** and **MacOS**.

The source code for the migration temporary location will be [src_netcore3](https://github.com/chromelyapps/Chromely/tree/master/src_netcore3).

This page will be continually updated based on feedbacks.

Below are 3 main areas of focus. For comments, feedbacks please use [issue #135](https://github.com/chromelyapps/Chromely/issues/135) or [gitter](https://gitter.im/chromely_/Lobby?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)

- [Planned Projects Structure](#projects)
- [Planned New Features](#features)
- [Deprecation & Discontinued](#discontinued)
- [Nice To Have](#nicetohave)
- [Running the Demos](#demos)

<a name="projects"/>

### Planned Projects Structure

All projects will be .NET Standard 2.0

- Chromely.Core - no dependencies.
- Chromely.CefGlue - depends on Chromely.Core and embeds CefGlue source code and CefGlue default handlers.
- Chromely - primary - depends on Chromely.CefGlue and includes native gui implementation for Win, Linux and MacOS. All other non-CefGlue customization will be done here.


<a name="features"/>

### Planned New Features

- MacOS support using native Cocoa API
- Full IOC - implementing - PR - https://github.com/chromelyapps/Chromely/pull/106
- MVC- styled controller actions as discussed in https://github.com/chromelyapps/Chromely/issues/91
- [LitJson](https://github.com/LitJSON/litjson) will be replaced by [System.Text.Json](https://www.nuget.org/packages/System.Text.Json/).
- Optional configuration file - [chromelyconfig.json](https://github.com/chromelyapps/Chromely/blob/master/src_netcore3/Demos/CrossPlatDemo/chromelyconfig.json)
- Storable App/User settings  - [IChromelyAppSettings](https://github.com/chromelyapps/Chromely/blob/master/src_netcore3/Chromely.Core/IChromelyAppSettings.cs).

<a name="discontinued"/>

### Deprecation & Discontinued

- Winapi will be removed for .NET Core 3. Win32 pinvoke functionalities will be sourced in [pinvoke.net](https://www.pinvoke.net/), [shintadono's Win32](https://github.com/shintadono/Win32) and other MIT licensed projects.
- CefSharp will no longer be supported.
- Default Sup-process will be removed for Windows. Sub-process is configurable and developers who need it can include sub-process fullpath in configuration.  
- Real-time with Websocket server will be removed.

<a name="nicetohave"/>

### Nice To Have
- TODO

<a name="demos"/>

### Running the Demos
Same for all platforms - Windows, Linux and MacOS

````csharp
class Program
{
   [STAThread]
   static void Main(string[] args)
   {
       AppBuilder
       .Create()
       .UseApp<DemoChromelyApp>()
       .Build()
       .Run(args);
    }
}
````
See - [CrossDemo](https://github.com/chromelyapps/Chromely/tree/master/src_netcore3/Demos/CrossPlatDemo) for more info.
Tested on:
- Windows - Windows 10
- Linux - Ubuntu 18.04.3 (LTS) x64
- MacOS - macOS Mojave	10.14.6

#### MacOS Screenshots
![](https://github.com/chromelyapps/Chromely/blob/master/Screenshots/netcore3/mac/mac1.PNG)
![](https://github.com/chromelyapps/Chromely/blob/master/Screenshots/netcore3/mac/mac2.PNG)
![](https://github.com/chromelyapps/Chromely/blob/master/Screenshots/netcore3/mac/mac3.PNG)
![](https://github.com/chromelyapps/Chromely/blob/master/Screenshots/netcore3/mac/mac4.PNG)