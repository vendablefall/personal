# Go — notes for Lexi

Senior-architect speed notes. Not a beginner tutorial.

**Interactive twin:** open the [Go for cloud architects](https://cursor.com/canvas/store-469c2d36-9988-4c23-8621-6472a25292b0/9caaa83b-f2c3-45f1-a214-edaaa79b61ad) canvas beside chat.

## Mental model

Go is a small language + big stdlib + boring concurrency. You trade inheritance fireworks for fast compile, static binaries, and goroutines that scale.

| Unlearn | In Go |
| --- | --- |
| Classes / inheritance | Structs + interfaces (implicit) |
| Exceptions | `return err`; check explicitly |
| Async/await | Goroutines + channels / sync |
| Heavy DI frameworks | Constructors + interfaces you own |
| Null / undefined | `nil` for pointers, slices, maps, interfaces |
| Shared mutable cleverness | Share memory by communicating |

## Day-one syntax

```go
package main

import (
  "fmt"
  "net/http"
)

func main() {
  http.HandleFunc("/health", func(w http.ResponseWriter, r *http.Request) {
    fmt.Fprintln(w, "ok")
  })
  http.ListenAndServe(":8080", nil)
}
```

- `y := 3` short declare; `Capitalized` = exported across packages
- Slices: `append`; maps: `v, ok := m[k]`; `defer` for cleanup (LIFO)
- Pointer receivers when the method mutates or the type is large

## Errors & interfaces

```go
u, err := Load(id)
if err != nil {
  return fmt.Errorf("handler: %w", err)
}
if errors.Is(err, ErrNotFound) { /* ... */ }
```

Interfaces are satisfied *implicitly*. Keep them small; define them on the consumer side. Live in `io.Reader`, `io.Writer`, `context.Context`.

## Concurrency

- `go f()` — lightweight; pass `context` for cancel
- Channels for hand-off / pipelines; mutexes for tiny critical sections
- `sync.WaitGroup`, `select`, `golang.org/x/sync/errgroup` for real services

## Tooling

```bash
go mod init github.com/you/app
go get example.com/pkg@v1.2.3
go mod tidy
go build ./...
go test -race ./...
go vet ./...
gofmt -w .
```

Layout that scales: `cmd/`, `internal/`, optional `pkg/`, `go.mod`.

## Cloud checklist

- Context on every outbound call; timeouts on clients and servers
- Structured logging (`slog`); `/healthz` + `/readyz`
- Graceful `Shutdown` on SIGINT/SIGTERM
- Single static binary → simple containers; `GOOS`/`GOARCH` cross-compile

## Practice path

1. CLI: JSON in → JSON out (`encoding/json`, flags)
2. HTTP CRUD with `net/http` + sqlite
3. Same API + worker pool + context cancel
4. Containerize; load-test
5. OpenTelemetry + structured logs

## Keep close

- [Tour of Go](https://go.dev/tour)
- Effective Go + [Go Proverbs](https://go-proverbs.github.io/)
- *The Go Programming Language* (Donovan & Kernighan)

**Proverbs:** Clear is better than clever. Errors are values. Don't communicate by sharing memory; share memory by communicating. A little copying is better than a little dependency. The bigger the interface, the weaker the abstraction.
