```go
func getAlbums(c *gin.Context) {
  c.IndentedJSON(http.StatusOK, albums)
}
```

- `gin.Context` is the most important part of Gin. It carries request details, validates and serializes JSON, and more.
- `Context.IndenedJSON` serializes the slice into JSON, adding it to the response
- `http.statusOK` is a constant from the `net/http` package to indicate 200 OK

```go
func main() {
  router := gin.Default()
}
```

- Initialize a Gin router using `Default`