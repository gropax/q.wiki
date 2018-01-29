```
GET www.example.com/articles/123
```
```json
{
  "data": {
      "type": "articles",
      "id": "123",
      "attributes": {
        "author": "tilapin",
        "body": "Today I went to the grocery store ...",
	"title": "My first article"
      }
    }
  },
  "links": {
    "self": "http://example.com/articles/123"
  }
}
```

```zsh
$ qget article 123
{"data":{"type":"articles","id":"123","attributes":{"title":"Myfirstarticle","body":"TodayIwenttothegrocerystore...","author":"tilapin"}}},"links":{"self":"http://example.com/articles/123"}}
```
```