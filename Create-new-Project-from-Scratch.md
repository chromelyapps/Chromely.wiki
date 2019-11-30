- [Important](#important)
- [Create a blank Project](#createBlankProject)
- [Configuration Mananger](#configurationMananger)
- [Installing NuGet packages](#installNugetPackages)
- [Setting up Required Project files](#setupProjectFiles)
- [Run Application](#runApplication)
- [Remove Console Window](#removeConsole)

<a name="important">

## Important

*Some notes before starting off.*
* Visual Studio 2019 or Visual Studio Code is preferred but any editor can be used.
* With Chromely you can create x64 applications. You can try building x86 applications but that is not supported.
* While this article doesn't cover .NET Framework development, the project setup is fairly the same.

**If you don't want to build from scratch, you can also [Create a Project from Templates](https://github.com/chromelyapps/Chromely/wiki/create-new-project-from-templates).**


<a name="createBlankProject">

## Create a blank project

To create a new project, you will need to create a .NET Core 3 Console Project

> If .NET Core is not installed (for ex. running an older version of Visual Studio) you can acquire it from the Visual Studio Installer or you can downloaded it from [https://dotnet.microsoft.com/download/dotnet-core/3.0)](https://dotnet.microsoft.com/download/dotnet-core/3.0).

![](assets/gifs/vs2019-create-core-console-project.gif)


<a name="configurationMananger">

## Configuration Mananger

To make sure that Visual Studio builds the application for 64-bit, we will need to define this in the **Configuration Mananger**

![](assets/gifs/project-set-configuration-mananger.gif)

<a name="installNugetPackages">

## Installing NuGet packages


| Package | Version | Package Manager | .NET CLI
|---|---|---|---|
| Chromely | ![Nuget](https://img.shields.io/nuget/v/Chromely.svg) | `Install-Package Chromely.Core -Version 5.0.0-pre01` | `dotnet add package Chromely.Core --version 5.0.0-pre01` |
>Or install through the NuGet Package Manager GUI

<a name="setupProjectFiles">

## Setting up Required Project files

    app/
        chromely.html
    DemoChromelyApp.cs
    Program.cs

1. Create a folder called **app** and in it a html file **chromely.html** 

````html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <title>Chromely</title>
</head>

<body>
    Hello World!
</body>

</html>
````
Make sure that the **chromely.html** file has **Copy to Output Directory** set to **Copy Always**. You can check this through the file's **Properties Window** (Right-click on the file and choose **Properties**).


2. Next open Program.cs, and replace the default code with the snippet below.

````csharp
using Chromely.Core;

namespace My_Chromely_App
{
    class Program
    {
        static void Main(string[] args)
        {
            // basic example of the application builder
            AppBuilder
            .Create()
            .UseApp<DemoChromelyApp>()
            .Build()
            .Run(args);
        }
    }
}
````

3. And create the **DemoChromelyApp** class.

````csharp
using Chromely;
using Chromely.Core;

namespace My_Chromely_App
{
    class DemoChromelyApp : BasicChromelyApp
    {
        public override void Configure(IChromelyContainer container)
        {
            base.Configure(container);
            // other container configuration can be placed here
        }
    }
}
````


<a name="runApplication">

## Run Application

You are now ready to build/debug the demo application.
 
![](assets/images/run-blank-project.png)



<a name="removeConsole">

## Remove Console Window

You can remove the console window by changing the **Output type** of the **project** from **Console Application** to **Windows Application** (Right-click on the project and choose **Properties**)

![](assets/images/project-change-output-type.png)
