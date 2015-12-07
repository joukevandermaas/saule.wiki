> **Note**: You need at least Saule 1.3 for this to work.

Saule supports queryable endpoints. These endpoints allow users of
your API to specify constraints on the results. Saule will automatically
apply the query to the `IQueryable<T>` or `IEnumerable<T>` you return from
your action methods.

Saule uses LINQ internally, so queries will be evaluated lazily. If you use
e.g. Entity Framework to generate the `IQueryable<T>`s, the query is executed
on the database, rather than in memory.

To enable queries on an endpoint, simply add the `AllowsQueryAttribute` to
the action method:

```csharp
[HttpGet]
[AllowsQuery]
[Route('api/people')]
public IQueryable<Person> GetPeople()
{
    return Database.People.FindAll();
}
```

> **Note**: As of version 1.3, Saule only supports the `sort` query parameter.
> The same attribute will support filtering and other queries in the future.

```
GET mywebsite.com/api/people?sort=last-name,-age
```

```json
{
  "data": [
    {
      "type": "person",
      "id": "0",
      "attributes": {
        "first-name": "Sheba",
        "last-name": "Bockman",
        "age": 20
      },
      "links": {
        "self": "http://example.com/people/0/"
      }
    },
    {
      "type": "person",
      "id": "3",
      "attributes": {
        "first-name": "Eugenie",
        "last-name": "Bockman",
        "age": 6
      },
      "links": {
        "self": "http://example.com/people/3/"
      }
    },
    {
      "type": "person",
      "id": "4",
      "attributes": {
        "first-name": "Larissa",
        "last-name": "Summers",
        "age": 70
      },
      "links": {
        "self": "http://example.com/people/4/"
      }
    },
    {
      "type": "person",
      "id": "1",
      "attributes": {
        "first-name": "Vergie",
        "last-name": "Summers",
        "age": 47
      },
      "links": {
        "self": "http://example.com/people/1/"
      }
    },
    {
      "type": "person",
      "id": "2",
      "attributes": {
        "first-name": "Francisco",
        "last-name": "Summers",
        "age": 41
      },
      "links": {
        "self": "http://example.com/people/2/"
      }
    }
  ],
  "links": {
    "self": "http://example.com/api/people?sort=last-name,-age"
  }
}
```
