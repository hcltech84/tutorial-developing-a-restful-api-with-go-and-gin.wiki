To keep thing simple, you'll store data in memory.

```bash
touch main.go
```

`main.go`

```go
package main

type album struct {
  ID string `json:"id"`
}
```

Struct tag such as `json:"id"` specifies the field name when the struct is serialized into JSON