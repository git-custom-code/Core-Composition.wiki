The lifetime of a service can be configured by using **_Lifetime.Transient_**, **_Lifetime.Singleton_** or **_Lifetime.Scoped_** as parameter for the **_Export_** attribute. These enumeration values map directly to lightinject's **_PerRequestLifetime_**, **_PerContainerLifetime_** and **_PerScopeLifetime_**.


### Lifetime.Transient
Register a service with **_Lifetime.Transient_** if you want the service container to create a new instance every time you request the service ...
```csharp
[Export(Lifetime.Transient)]
public sealed class Foo
{ }
```
... this is the equivalent to registering the type with a per request lifetime
```csharp
container.Register<Foo, Foo>(new PerRequestLifetime())
```
### Lifetime.Singelton
Register a service with **_Lifetime.Singleton_** if you want the service container to create only one instance of the  service ...
```csharp
[Export(Lifetime.Singleton)]
public sealed class Foo
{ }
```
... this is the equivalent to registering the type with a per container lifetime
```csharp
container.Register<Foo, Foo>(new PerContainerLifetime())
```
### Lifetime.Scoped
Register a service with **_Lifetime.Scoped_** if you want the service container to create only one instance of the service per scope (i.e. a web request) ...
```csharp
[Export(Lifetime.Scoped)]
public sealed class Foo
{ }
```
... this is the equivalent to registering the type with a per scope lifetime
```csharp
container.Register<Foo, Foo>(new PerScopeLifetime())
```