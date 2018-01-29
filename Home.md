# Gestion de ressources `qres`

```
GET /articles/1 HTTP/1.1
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
$ qget article 123 --raw
{"data":{"type":"articles","id":"123","attributes":{"title":"Myfirstarticle","body":"TodayIwenttothegrocerystore...","author":"tilapin"}}},"links":{"self":"http://example.com/articles/123"}}
$ qget article 123
<articles:123>
$ qget article 123 title

```
