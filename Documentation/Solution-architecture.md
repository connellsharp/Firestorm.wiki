# Solution architecture

## Core
At the heart of Firestorm is a small set of interfaces and classes defining the types of resources and what you can do with them.

- **Scalars** are single values i.e. strings, numbers, dates and bools.
- **Items** are a set of unique field names that describe an object mapped to another resource value.
- **Collections** contain several items that can be identified, queried and grouped.
- **Dictionaries** are collections that have been grouped by a specific field.

## Core Web
Just outside that, another set of classes set-out a common way to describe resource data and actions that are transmitted.

- Resource Body
- Feedback
    - Acknowledgement says the request has been fulfilled.
    - Error states someone went wrong when processing the request.
    - Multi Response is an array of Feedback responses

## Endpoints
Endpoints are **consumers** of Firestorm Core that expose a RESTful API.

![image.png](.attachments/image-caba399a-c414-4ef3-964b-fc3c6d44664f.png)

Resources are queried and updated using implementations of `IRestEndpoint`, e.g. `RestCollectionEndpoint`, `RestItemEndpoint`, `RestScalarEndpoint`.

`IRestEndpoint` defines a `Next` method, allowing the endpoints to be chained together.

    Root.Next("artists").Next("123").Next("name").GetAsync();

#### Formatting
Serialises and deserialises resource bodies into common web data formats.

- JSON
- XML
- YAML
- URL Encoded

#### Start

Defines an `IStartResourceFactory` interface to get the first resource in the chain.

There are several implementations for different web frameworks:
- ASP.NET Core
- OWIN
- Web API

## Engine
The Engine is an **implementation** of Firestorm Core that uses Expression Trees to build queries for an `IQueryable`.

![image.png](.attachments/image-a43ace8a-e28d-4f38-9971-70d857d8df43.png)

Defines an `IEngineContext` to be used in Engine resources. The context contains interfaces that describe how to:

- Manage the data transaction lifetime.
- Query and add to the data repository.
- Identify items within a collection.
- Read and write fields.
- Check the request is authorised.

#### Additives
Provides logic to create common field readers and writers from `PropertyInfo`, `LambdaExpression`, delegates and others.

#### Data
Defines an `IDataSource` interface to manage the data transaction and get repositories for the item types.

#### Implementation
The **implementation** of Firestorm Core resources. Resources are implemented by passing an `IEngineContext` instance around as the resources are navigated.

`RestEngineCollection<>`, `RestEngineItem<>`, `RestEngineScalar<>` all require the `IEngineContext` instance as a constructor parameter.

## Stems
Stems provides ways to decorate classes to describe your REST API.

![image.png](.attachments/image-d5d955fa-3bac-4c4d-828d-c6b64bd3910b.png)

Each `Stem<>` class handles one item type (for example a DTO or auto-generated Entity class) and maps API behaviours to its members.

#### Attributes
Defines the attributes used to decorate Stem classes and defines ways to analyse them to build Definitions.

- **Basic**: Currently all the attributes. `Get`, `Set`, `Identifier`, `Authorize`, etc.

#### Fuel
Contains **implementations** of the interfaces used by the Engine, providing a `StemEngineContext` that uses a cached analysis of the Definitions.

Cache is built using factories and resolvers from the `IStemsFeatureSet` objects in the `StemConfiguration`. Feature sets are defined in derived libraries. Additional feature sets can be installed separately.

- **Essential**: builds the expressions and delegates from the main `Get`, `Set` attributes.
- **Substems**: navigate though sub-collections and sub-items defined with the `Substem` attribute.

#### Roots
The Roots library provides an `IRootResourceFactory` interface that give the root directory.

There are two main implementations:
- **Derive**: Create `Root<>` classes that handle the same type of item as the `Stem<>` class.
- **DataSource**: Pass in an implementation of `IDataSource` and decorate Stems with the `DataSourceRoot` attribute.

And the top library that ties it all together:
- **Start**: Defines the `StemsStartResourceFactory` to tie this all into the `Endpoints.Start`.

# Overall

![image.png](.attachments/image-b7199cf0-a761-4de2-9fd3-c9ff46122de1.png)