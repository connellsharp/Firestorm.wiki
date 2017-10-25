# Configuring Firestorm

Firestorm starting endpoints will all accept a `FirestormConfiguration` object in the main startup method, for example as a parameter in `app.UseFirestorm` in ASP.NET Core and OWIN.

This object contains hierarchical configuration data and components used by various parts of the Firestorm architecture.

A typical configuration may look like this:

```csharp
new FirestormConfiguration
{
    EndpointConfiguration = new RestEndpointConfiguration
    {
        ResponseContentGenerator = new StatusCodeResponseContentGenerator(),
        QueryStringConfiguration = new CollectionQueryStringConfiguration(),
        RequestStrategies = new UnsafeRequestStrategySets()
    },
    StartResourceFactory = new StemsStartResourceFactory
    {
        RootFactory = new DataSourceRootFactory
        {
            DataSource = new EntitiesDataSource<YourApplicationModel>(),
            StemsNamespace = "YourApplication.Stems"
        },
        StemConfiguration = new DefaultStemConfiguration
        {
            NamingConventionSwitcher = new DefaultNamingConventionSwitcher(),
            AutoPropertyMapper = new DefaultPropertyAutoMapper(),
            DependencyResolver = null,
        }
    }
}
```

So let's break that down...

## FirestormConfiguration

Defined in `Firestorm.Endpoints.Start`, this parent object contains two vital components for any Firestorm API.

- The `EndpointConfiguration` object configures the interaction between the API request from the client and Firestorm resources.

    - The `ResponseContentGenerator` gets the objects for returning to the client  in the response body, based on objects defines in `Firestorm.Core.Web`.
    - The `QueryStringConfiguration` defines which keywords and operators can be used in querystrings.
    - The `RequestStrategies` property contains several strategy sets defining what *unsafe* methods (e.g. POST, PUT, PATCH) should do to the different resource types.

- The `IStartResourceFactory` implementation defines how to get the starting `IRestResource` i.e. the root directory of the API. All other resources are navigated to as ancestors of this resource.

You can think of these as how to handle the front and back end of Firestorm Endpoints. The front being the web requests that come from your API technology (e.g. OWIN, Web API) and the back being the Firestorm resources.

## StemsStartResourceFactory

To use Stems to describe your resources, we set `StartResourceFactory = new StemsStartResourceFactory`.

Defined in`Firestorm.Stems.Roots.Core`, it works similarly to the FirestormConfiguration object and contains two properties.

- The `StemsConfiguration` configures how the application's Stem .NET objects are utilised.

    - The `NamingConventionSwitcher` converts the client request field names to .NET Stem member names.
    - The `DependencyResolver` resolves dependencies for constructor parameters on Stem classes.
    - The `AutoPropertyMapper` finds Expressions for Stem properties that do not return Expressions.
    - The `FeatureSets` resolves dependencies used within the Stems library, used to extend the functionality.

- The `IRootResourceFactory` implementation defines which Stem classes are used and how to get the start resource.

Again, you can think of these as configuring the front and back end of Firestorm Stems. The front being your application's `Stem` classes and the back being the root data.

## DataSourceRootFactory

There are a couple of options for the `IRootResourceFactory` implementation, see [Roots](/Tutorial/Roots). Here, we use the `DataSourceRootFactory` that creates roots from an `IDataSource` implementation.

- The `StemTypes` property is an optional enumerable of `Type` objects. Each type must derive from `Stem<>`.
- The `StemsNamespace` property optionally allows Firestorm to search for all types in the given namespace, as well as or instead of the `StemTypes` above.
- The `DataSource` defines how to get the repository and data transaction objects for the Engine.

## EntitiesDataSource<TModel>

The data source type name for Entity Framework and Entity Framework Core.

The `TModel` is your database context type that contains the `.Set<TEntity>()` method. The rest is driven from that.

