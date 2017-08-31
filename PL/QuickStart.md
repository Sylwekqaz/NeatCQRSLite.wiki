 __NeatCQRSLite__ jest podzielony na dwie paczki:

## Neat.CQRSLite.Contract

Jest to kontrakt pomiędzy użytkownikiem a frameworkiem. Zawiera interfejsy szyn komend, zapytań i zdarzeń, zawiera również interfejsy dzięki którym użytkownik będzie mógł oznaczać swoje klasy między innymi: komendy, walidatory komend i handlery komend. Dzięki kontraktowi komponenty docelowego rozwiązania nie będą musiały znać implementacji CQRS, a podmiana implementacji szyn będzie się wiązała tylko z wymianą paczek Nuget lub zaimplementowaniu na własną rękę odpowiednich interfejsów.

__Tą paczkę załączamy wszędzie w projekcie gdzie korzystamy z CQRS'a__

### Instalacja

Otwieramy __NuGet Package Manager__ zaznaczamy checkbox przy _include prerelease_ i wyszukujemy `Neat.CQRSLite.Contract`

Alternatywnie paczkę można zainstalować przy użyciu __Package Manager Console__ wpisując polecenie 

```
PM> Install-Package Neat.CQRSLite.Contract -IncludePrerelease
```

## Neat.CQRSLite.CQRS

Projekt zawiera implementację szyn komend, zapytań i zdarzeń zawartych w kontrakcie. 

__Ta paczka wymagana jest tylko w miejscu inicjalizacji kontenera DI__

### Instalacja

Otwieramy __NuGet Package Manager__ zaznaczamy checkbox przy _include prerelease_ i wyszukujemy `Neat.CQRSLite.CQRS`

Alternatywnie paczkę można zainstalować przy użyciu __Package Manager Console__ wpisując polecenie 

```
PM> Install-Package Neat.CQRSLite.CQRS -IncludePrerelease
```

Następnie musimy zarejestrować następujące typy w kontenerze DI. 
``` 
QueryBus jako IQueryBus
EventBus jako IEventBus
CommandBus jako ICommandBus
Assistant
Func<Type, IQueryPerformer>
Func<Type, ICommandHandler>
Func<Type, ICommandValidator>
Func<Type, IEnumerable<IEventHandler>>
```

Tutaj przykład z użyciem biblioteki __SimpleInjector__

``` csharp
//register cqrs buses
_container.Register<IQueryBus, QueryBus>(Lifestyle.Scoped);
_container.Register<IEventBus, EventBus>(Lifestyle.Scoped);
_container.Register<ICommandBus, CommandBus>(Lifestyle.Scoped);
_container.Register<Assistant>(Lifestyle.Scoped);

//register resolving functions
_container.Register(() =>
{
    var ctx = _container;
    return new Func<Type, IQueryPerformer>(
        type => (IQueryPerformer) ((IServiceProvider) ctx).GetService(type));
}, Lifestyle.Scoped);

_container.Register(() =>
{
    var ctx = _container;
    return new Func<Type, ICommandHandler>(
        type => (ICommandHandler) ((IServiceProvider) ctx).GetService(type));
}, Lifestyle.Scoped);

_container.Register(() =>
{
    var ctx = _container;
    return new Func<Type, ICommandValidator>(
        type => (ICommandValidator) ((IServiceProvider) ctx).GetService(type));
}, Lifestyle.Scoped);

_container.Register(() =>
{
    var ctx = _container;
    return new Func<Type, IEnumerable<IEventHandler>>(type => ctx.GetAllInstances(type)
        .Cast<IEventHandler>());
}, Lifestyle.Scoped);

//register cqrs handlers
var assemblies = new[] {Assembly.GetExecutingAssembly() /* , ... */};
_container.Register(typeof(ICommandHandler<>), assemblies, Lifestyle.Transient);
_container.Register(typeof(ICommandValidator<>), assemblies, Lifestyle.Transient);
_container.RegisterCollection(typeof(IEventHandler<>), assemblies);
_container.Register(typeof(IQueryPerformer<,>), assemblies, Lifestyle.Transient);
```
