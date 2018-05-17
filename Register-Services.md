
```csharp
[Export(typeof(IBar))]
public sealed class Foo : IFoo, IBar
{ }
```
```csharp
[Export(typeof(IFoo))]
[Export(typeof(Foo))]
public sealed class Foo : IFoo, IBar
{ }
```