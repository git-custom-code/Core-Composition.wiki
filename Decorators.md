### Decorator for multiple service implementations
If you want to register a decorator for multiple service implementations you can add a **_Decorator_** attribute to the type that implements your decorator ...
```csharp
[Export(ServiceName = "Foo")]
public sealed class Foo : IFoo
{ }

[Export(ServiceName = "Bar"]
public sealed class Bar : IFoo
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
... this will be the equivalent to the following lightinject method calls
```csharp
container.Register<IFoo, Foo>("Foo", new PerRequestLifeTime());
container.Register<IFoo, Bar>("Bar", new PerRequestLifeTime());
container.Decorate(new DecoratorRegistration
    {
        CanDecorate = (s => true),
        ImplementingType = typeof(FooDecorator),
        ServiceType = typeof(IFoo)
    });
```