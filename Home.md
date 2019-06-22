### Quick Start
1) Configure [LightInject](https://github.com/seesharper/LightInject)'s _**ServiceContainer**_ to use attribute conventions and automatically register your assemblies
``` csharp
using LightInject;
using CustomCode.Core.Composition;

var container = new ServiceContainer();
container.UseAttributeConventions();
container.RegisterIocVisibleAssemblies();
```
2) Add an _**IocVisibleAssemblyAttribute**_ to each assembly that should be registered
``` csharp
using CustomCode.Core.Composition;

[assembly: IocVisibleAssembly]
```
3) Add an _**ExportAttribute**_ to each type that should be registered
``` csharp
using CustomCode.Core.Composition;

[Export]
public sealed class Foo : IFoo
{ }
```

### Table of contents

[Getting started](https://github.com/git-custom-code/Core-Composition/wiki/Register-Services)

[Control service lifetime](https://github.com/git-custom-code/Core-Composition/wiki/Lifetime)

[Use conventions](https://github.com/git-custom-code/Core-Composition/wiki/Conventions)

[Add decorators](https://github.com/git-custom-code/Core-Composition/wiki/Decorators)