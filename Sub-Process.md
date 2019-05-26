CefGlue Sub-Process
---
Chromely provides cross-platform implementations of Sub-process in [Subproceses](https://github.com/chromelyapps/Chromely/tree/master/src/Subprocesses). This is based on [CEF Sub-process Description](https://bitbucket.org/chromiumembedded/cef/wiki/GeneralUsage#markdown-header-separate-sub-process-executable) and [CefSharp implementation](https://github.com/cefsharp/CefSharp/tree/master/CefSharp.BrowserSubprocess).

The sub-process projects can be used for:
- Windows x86 and x64
- Linux x64
- Mac x64 

### On Windows
All CefGlue Windows applications can use a default sub-process. To use the the default sub-process on Windows nothing needs configured.

A typical sub-process Windows app will look like:
![](https://github.com/chromelyapps/Chromely/blob/master/Screenshots/subprocess.png)

### On Linux 
For Linux applications, the developer needs to publish and configure a sub-process executable using the [Chromely.CefGlue.Linux.Subprocess](https://github.com/chromelyapps/Chromely/tree/master/src/Subprocesses/Chromely.CefGlue.Linux.Subprocess) project and configures it as described below.

### On Mac 
For Mac applications, the developer needs to publish and configure a sub-process executable using the [Chromely.CefGlue.Mac.Subprocess](https://github.com/chromelyapps/Chromely/tree/master/src/Subprocesses/Chromely.CefGlue.Mac.Subprocess)  project and configures it as described below.

### Configuring a Sub-process

On Windows to set or unset the default configuration. This set to "true" by default.

```csharp                
var config = ChromelyConfiguration
               .Create()
                .....
               .UseDefaultSubprocess(true | false)
                .....
````

For Linux, Mac and to override Windows default setting:

```csharp 
var config = ChromelyConfiguration
             .Create()
              .....
             .WithCustomSetting(CefSettingKeys.BrowserSubprocessPath, full_path_to_subprocess)
             ....
````

CefSharp Sub-Process
---
Chromely uses CefSharp sub-process as-is as provided by CefSharp. For more info please check [CefSharp General Usage](https://github.com/cefsharp/CefSharp/wiki/General-Usage#processes).