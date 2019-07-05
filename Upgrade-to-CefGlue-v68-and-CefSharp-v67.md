# Please Note!

*** **_For note on more recent versions please see [Upgrade to CefGlue v70 and CefSharp v71](https://github.com/chromelyapps/Chromely/wiki/Upgrade-to-CefGlue-v70-and-CefSharp-v71)._**

Prior to upgrade of CefGlue v68 and CefSharp v67, Chromely on Windows uses the "blackbox" approach to Winapi window creation - [see here](https://github.com/prasannavl/WinApi/blob/master/Samples/Sample.SimpleWindow/Program.cs). This approach encapsulates the window creation and details are hidden.

However since upgrading to CefGlue v68 and the removal of SingleProcess option see [1](https://gitlab.com/xiliumhq/chromiumembedded/cefglue/commit/97b0553e9e13af4a95921413a19b7fa42fb00a35) and [2](https://magpcss.org/ceforum/viewtopic.php?f=6&t=16162#p39038), the "blackbox" approach creates a separate window besides the main window. Looks like the MultiProcess option is not in sync with the "blackbox" approach. As a result, Chromely Winapi will now use the Win32 approach windows creation [see here](https://github.com/prasannavl/WinApi/blob/master/Samples/Sample.Win32/Program.cs). This way there is a better control on when the browser and actual window are created.

As a result the way Chromely is created will change. For newer approach, please see the [Demo Projects](https://github.com/mattkol/Chromely/tree/master/src/Demos). 
Below the differences will be highlighted.

### Getting started with CefGlue prio to version 68
````csharp
class Program
{
   static int Main(string[] args)
   {
      var startUrl = "https://google.com";

      var config = ChromelyConfiguration
                     .Create()
                     .WitAppArgs(args)
                     .WithHostSize(1000, 600)
                     .WithStartUrl(startUrl);

     var factory = WinapiHostFactory.Init();
     using (var window = factory.CreateWindow(() => new CefGlueBrowserHost(config),
           "chromely", constructionParams: new FrameWindowConstructionParams()))
      {
         window.SetSize(config.HostWidth, config.HostHeight);
         window.CenterToScreen();
         window.Show();
         return new EventLoop().Run(window);
     }
  }
}
- Creates Chromely window of size 1000 x 600 pixels.
- Sets the window title to "chromely"
- Sets start url to "https://google.com"
- Centers the window 
````

### Getting started with CefGlue from version 68

````csharp
class Program
{
   static int Main(string[] args)
   {
      var startUrl = "https://google.com";

      var config = ChromelyConfiguration
                      .Create()
                      .WithHostMode(WindowState.Normal, true)
                      .WithHostTitle("chromely")
                      .WithHostIconFile("chromely.ico")
                      .WitAppArgs(args)
                      .WithHostSize(1000, 600)
                      .WithStartUrl(startUrl);

      using (var window = new CefGlueBrowserWindow(config))
      {
         return window.Run(args);
      }
  }
}
- Creates Chromely window of size 1000 x 600 pixels.
- Sets the window title to "chromely"
- Sets start url to "https://google.com"
- Centers the window 
````

### Getting started with CefSharp prio to version 67

````csharp
class Program
{
   static int Main(string[] args)
   {
      var startUrl = "https://google.com";

      var config = ChromelyConfiguration
                     .Create()
                     .WithAppArgs(args)
                     .WithHostSize(1000, 600)
                     .WithStartUrl(startUrl);

     var factory = WinapiHostFactory.Init();
     using (var window = factory.CreateWindow(() => new CefSharpBrowserHost(config),
           "chromely", constructionParams: new FrameWindowConstructionParams()))
      {
         window.SetSize(config.HostWidth, config.HostHeight);
         window.CenterToScreen();
         window.Show();
         return new EventLoop().Run(window);
     }
  }
}
- Creates Chromely window of size 1000 x 600 pixels.
- Sets the window title to "chromely"
- Sets start url to "https://google.com"
- Centers the window 
````


### Getting started with CefSharp from version 67

````csharp
class Program
{
   static int Main(string[] args)
   {
      var startUrl = "https://google.com";

      var config = ChromelyConfiguration
                      .Create()
                      .WithHostMode(WindowState.Normal, true)
                      .WithHostTitle("chromely")
                      .WithHostIconFile("chromely.ico")
                      .WitAppArgs(args)
                      .WithHostSize(1000, 600)
                      .WithStartUrl(startUrl);

      using (var window = new CefSharpBrowserWindow(config))
      {
         return window.Run(args);
      }
  }
}
- Creates Chromely window of size 1000 x 600 pixels.
- Sets the window title to "chromely"
- Sets start url to "https://google.com"
- Centers the window 
````