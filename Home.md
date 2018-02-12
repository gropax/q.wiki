# Gestion de ressources `qres`
## Commandes génériques
Les commandes génériques doivent permettre de manipuler des ressources sans aucune connaissances préalables des structures de données et de l'API. On accède aux ressources directement par leurs URLs.

### `show`
```
GET http://example.com/articles/1 HTTP/1.1
Accept: application/vnd.api+json
```
```json
HTTP/1.1 200 OK
Content-Type: application/vnd.api+json

{
  "links": {
    "self": "http://example.com/articles/1"
  },
  "data": {
    "type": "articles",
    "id": "1",
    "attributes": {
      "title": "JSON API paints my bikeshed!"
    },
    "relationships": {
      "author": {
        "links": {
          "related": "http://example.com/articles/1/author"
        }
      }
    }
  }
}
```
```bash
$ qget http://example.com/articles/1
```

### `create`
### `update`
### `destroy`

## Configuration de ressources

```bash
$ qget article 123 --raw
{"data":{"type":"articles","id":"123","attributes":{"title":"Myfirstarticle","body":"TodayIwenttothegrocerystore...","author":"tilapin"}}},"links":{"self":"http://example.com/articles/123"}}
$ qget article 123
<articles:123>
$ qget article 123 title
```