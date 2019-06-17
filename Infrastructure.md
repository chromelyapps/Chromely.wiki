Chromely adapts very lightweight reliable open source frameworks to do logging, dependency injection (IoC) and Json serialization. Both logging and IoC features are configurable and replaceable. The Json serializer too can be extended/replaced with new serializer(s) when custom handlers are implemented.

#### Logger
Chromely provides a simple default logger. The logging utility is at [SimpleLogger](https://github.com/mattkol/Chromely/blob/master/src/Chromely.Core/Infrastructure/SimpleLogger.cs). If the developer is satisfied with [SimpleLogger](https://github.com/mattkol/Chromely/blob/master/src/Chromely.Core/Infrastructure/SimpleLogger.cs) nothing needs to be done.

The default logger can also be configured - filename can be changed and a flag can be set if logs can be written to the console.

````csharp
ChromelyConfiguration config = ChromelyConfiguration
                              .Create()
                              .....
                              .UseDefaultLogger("logs\\chromely_new.log", true)
                              ....
````
A new logger (of type [IChromelyLogger](https://github.com/mattkol/Chromely/blob/master/src/Chromely.Core/IChromelyLogger.cs)) can be set.

````csharp
IChromelyLogger logger = new NewLogger();
ChromelyConfiguration config = ChromelyConfiguration
                              .Create()
                               ....
                              .WithLogger(logger)
                              ....
````


#### IoC Container
Chromely adapts Caliburn.Micro [SimpleContainer](https://github.com/Caliburn-Micro/Caliburn.Micro/blob/master/src/Caliburn.Micro.Core/SimpleContainer.cs). This is provided almost as-is. This is easily replaceable by a new container.

If the developer is satisfied with Calibrun.Micro  [SimpleContainer](https://github.com/Caliburn-Micro/Caliburn.Micro/blob/master/src/Caliburn.Micro.Core/SimpleContainer.cs) nothing needs to be done.

A new IOC container (of type [IChromelyContainer](https://github.com/mattkol/Chromely/blob/master/src/Chromely.Core/IChromelyContainer.cs)) can be set prior to setting the configuration object or set passing via constructor (create). *** This must be done prior to other registrations otherwise the default container will kick in during these registrations and will be lost (invalid). ONLY one IOC container is required.

````csharp
// The IOC container must implement the IChromelyContainer interface.
IChromelyContainer newContainer = new CustomContainer();
IoC.Container = newContainer;
````
Or:
````csharp
// The IOC container must implement the IChromelyContainer interface.
IChromelyContainer newContainer = new CustomContainer();
ChromelyConfiguration config = ChromelyConfiguration()
                              .Create(newContainer)
                              .....
````

####  Json Serializer
Chromely adapts [LitJson](https://github.com/lbv/litjson) for Json serialization. This is provided almost as-is.
