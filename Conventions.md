You can add a plain **_Export_** attribute to one of your types, without the need to specify any additional parameters.  
If you do so, the following conventions are used: 
### Types without interface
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
### Types with single interface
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
### Types with multiple interfaces
If you add a plain **_Export_** attribute to a type that implements multiple interfaces and none of the interface names matches the type name ...
```csharp
[Export]
public sealed class FooBar : IFoo, IBar
{ }
```
... this is the equivalent to registering the type once per interface with the interface as service type and a per request lifetime
```csharp
container.Register<IFoo, FooBar>(new PerRequestLifeTime());
container.Register<IBar, FooBar>(new PerRequestLifeTime());
```
### Types with multiple interfaces (and one interface with the same name as the type)
If you add a plain **_Export_** attribute to a type that implements multiple interfaces and one of the interface names matches the type name (e.g. a type with name **_Foo_** and an interface with name **_IFoo_**) ...
```csharp
[Export]
public sealed class Foo : IFoo, IBar
{ }
```
... this is the equivalent to registering the type for the interface with the same name with the interface as service type and a per request lifetime, but **not** for all other interfaces with different names
```csharp
container.Register<IFoo, Foo>(new PerRequestLifeTime());
```