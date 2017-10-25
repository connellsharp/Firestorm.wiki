Firestorm Stems are a neat way to describe your REST API by decorating your code with Attributes.

# Install package

```
PM> Install-Package Firestorm.Stems
```

# Derive

To create Stems, you must derive from the `Stem<>` class. An instance of this class is created once per API request.

```csharp
public class AuthorsStem : Stem<Author>
{

}
```

# Contents

- [Introduction](Stems-Intro)
- [Basics](Basics)
- [Auto mapping](Auto-mapping)
- [Identifiers](Identifiers)
- [Authorization](Authorization)
- [Substems](Substems)
- [Dependency Injection](Dependency-Injection)
- [Best practices](Best-practices)