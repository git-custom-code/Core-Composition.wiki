### Decorator
```csharp
[Export]
public sealed class Foo : IFoo
{ }

[Decorator(typeof(IFoo))]
public sealed class FooDecorator : IFoo
{
    public FooDecorator(IFoo foo)
    {
        DecoratedFoo = foo;
    }

    public IFoo DecoratedFoo { get; }
}
```
```csharp
container.Register<IFoo, Foo>(new PerRequestLifeTime());
container.Decorate(new DecoratorRegistration
    {
        CanDecorate = (s => true),
        ImplementingType = typeof(FooDecorator),
        ServiceType = typeof(IFoo)
    });
```