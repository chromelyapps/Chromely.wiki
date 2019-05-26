### dotnet cli Starter Template (64-bit)
1. Download template. Create an empty folder for the project and install.
````csharp
mkdir projectname
cd projectname
dotnet new chromelywin 

[If chromelywin is not available, please install with - 
   dotnet new -i "Chromely.CefGlue.Win.Template::*"
   if successful, run "dotnet new chromelywin" again.
]

````

2. Restore references.
````csharp
dotnet restore
````

3. Get Cef binaries.
````csharp
dotnet chromelycef.dll download v70 --cpu=x64 --dest="bin\Debug\netcoreapp2.1"

[For more options of  chromelycef.dll use- 
   dotnet chromelycef.dll download -h
]
````

4. Build project.
````csharp
dotnet build
````

5. **From Chromely.CefGlue.Winapi version 65 and upward, this should not be needed anymore. Unless step 3 fails.**

   If CEF binaries files/folders download is required, please check - [CefGlue Application Layout](CefGlue-Application-Layout).
    
6. Start application.
````csharp
dotnet run
````
#### Notes CefGlue v70 and higher
The template is configured to run sub-process by default. To change that please see [Sub-process](https://github.com/chromelyapps/Chromely/wiki/Sub-Process).

#### Notes CefGlue v66 and lower
1. The template is configured to run as a Single Process Cef application.
2. To change to Multi Process the project can be published as self-contained application. For more info check [Getting Started CefGlue Winapi (.NET-Core)](https://github.com/mattkol/Chromely/wiki/Getting-Started-CefGlue-Winapi-(.NET-Core)).