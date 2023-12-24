```go
func postAlbums(c *gin.Context) {
  var newAlbum album
  if err := c.BindJSON(&newAlbum); err != nil {
    return
  }
}
```

- `Context.BindJSON` binds the received JSON to newAlbum

Test adding a new album

```bash
curl http://localhost:8080/albums \
  --include \
  --header "Content-Type: application/json" \
  --request "POST" \
  --data '{"id": "4", "title": "The Modern Sound of Betty Carter", "artist": "Betty Carter", "price": 49.99}'
```

Retrieve all albums to confirm new album was added

```bash
curl http://localhost:8080/albums \
  --header "Content-Type: application/json" \
  --request "GET"
```