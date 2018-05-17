### Lifetime.Transient
Register a service with **_Lifetime.Transient_** if you want the service container to create a new instance every time the service is requested ...
```csharp
[Export(Lifetime.Transient)]
public sealed class Foo
{ }
```
... 
```csharp
container.Register<Foo, Foo>(new PerRequestLifetime())
```
### Lifetime.Singelton
```csharp
[Export(Lifetime.Singleton)]
public sealed class Foo
{ }
```

```csharp
container.Register<Foo, Foo>(new PerContainerLifetime())
```
### Lifetime.Scoped
```csharp
[Export(Lifetime.Scoped)]
public sealed class Foo
{ }
```

```csharp
container.Register<Foo, Foo>(new PerScopeLifetime())
```