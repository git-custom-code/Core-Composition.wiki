# Conventions
## Types without interface
If you add a plain **_Export_** attribute to a type that does not implement any interface ...
```csharp
[Export]
public sealed class Foo
{ }
```
... this is the equivalent to registering the type with a per request lifetime
```csharp
container.Register<Foo, Foo>(new PerRequestLifeTime());
```
## Types with single interface
If you add a plain **_Export_** attribute to a type that implements a single interface ...
```csharp
[Export]
public sealed class Foo : IBar
{ }
```
... this is the equivalent to registering the type with the interface as service type and a per request lifetime
```csharp
container.Register<IBar, Foo>(new PerRequestLifeTime());
```