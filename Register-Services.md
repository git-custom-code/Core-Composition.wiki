### Register a type once
In order to register a service you can simply add an **_Export_** attribute to the type at the class level and specify the service type and lifetime ...
```csharp
[Export(typeof(IBar), Lifetime.Transient)]
public sealed class Foo : IFoo, IBar
{ }
```
... doing so will be the equivalent to registering the type using the interface and a per request lifetime
```csharp
container.Register<IBar, Foo>(new PerRequestLifeTime());
```
### Register a type multiple times
There is no limit to the number of **_Export_** attributes. If needed the same type can be registered multiple times using either interface or class ...
```csharp
[Export(typeof(IFoo))]
[Export(typeof(Foo))]
public sealed class Foo : IFoo, IBar
{ }
```
... which will be the equivalent to registering the type twice using both class and interface and a per request lifetime
```csharp
container.Register<IFoo, Foo>(new PerRequestLifeTime());
container.Register<Foo, Foo>(new PerRequestLifeTime());
```