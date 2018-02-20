# Adding Firestorm Stems to an existing ASP.NET application with Entity Framework

This tutorial sets up a simple REST API using Stems.

We will hook onto an existing application built with Web API 2.0 and Entity Framework 6, from [this tutorial](https://docs.microsoft.com/en-us/aspnet/web-api/overview/data/using-web-api-with-entity-framework/).

## Clone the BookService repository

Clone the [BookService GitHub repository](https://github.com/MikeWasson/BookService) and open the solution.

## Add Firestorm packages

```nuget
PM> Install-Package Firestorm.AspNetWebApi2
PM> Install-Package Firestorm.Stems.All
PM> Install-Package Firestorm.EntityFramework6
```

## Add Firestorm to the Web API config

1. Open **App_Start/WebApiConfig.cs**
2. Add Firestorm to the config using the extension.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web.Http;

namespace BookService
{
    public static class WebApiConfig
    {
        public static void Register(HttpConfiguration config)
        {
            // Web API configuration and services

            // Web API routes
            config.MapHttpAttributeRoutes();

            config.Routes.MapHttpRoute(
                name: "DefaultApi",
                routeTemplate: "api/{controller}/{id}",
                defaults: new { id = RouteParameter.Optional }
            );
            
            // Firestorm
            config.SetupFirestorm("rest", new FirestormConfiguration {
                EndpointConfiguration = new RestEndpointConfiguration {
                    NamingConventionSwitcher = new VoidNamingConventionSwitcher()
                },
                StartResourceFactory = new StemsStartResourceFactory {
                    RootFactory = new DataSourceRootFactory {
                        DataSource = new EntityFrameworkDataSource<BookServiceContext>()
                    }
                }
            });
        }
    }
}
```

## Create the Stems

1. Create a new folder in the project root called **Stems**.
2. Create a new C# class file in here called **AuthorsStem.cs**.
3. Replace the contents of the file with the following code.

```csharp
using System;
using System.Collections.Generic;

namespace BookService.Stems
{
    [DataSourceRoot]
    public class AuthorsStem
    {
        [Identifier, Get]
        public int Id { get; set; }

        [Get, Set]
        public string Name { get; set; }
    }
}
```

4. Create a new C# class file in here called **BooksStem.cs**.
5. Replace the contents of the file with the following code.

```csharp
using System;
using System.Collections.Generic;

namespace BookService.Stems
{
    [DataSourceRoot]
    public class BooksStem
    {
        [Identifier, Get(Display.Nested)]
        public int Id { get; set; }

        [Get(Display.Nested), Set]
        public string Title { get; set; }

        [Get(Display.Nested)]
        public Expression<Func<Book, string>> AuthorName => b => b.Author.Name;

        [Get, Set]
        public int Year { get; set; }

        [Get, Set]
        public int Price { get; set; }

        [Get, Set]
        public string Genre { get; set; }
    }
}
```

These Stems will do the same thing as the `BooksController`, `AuthorsController` and the DTOs.

## Switch front-end to use Firestorm

Now you can use Firestorm instead of the Web API controllers.

We currently have both APIs running under different URLs. Firestorm is running under `/rest/`, so let's just switch the roots in the JavaScript.

1. Open **Scripts/app.js**.
2. Replace the `Uri` variables defined near the top with the Firestorm versions.

```js
    var booksUri = '/rest/books/';
    var authorsUri = '/rest/authors/';
```

## Run your solution

Run the solution. Everything should be working as before, but now using Firestorm.