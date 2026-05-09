## Cursor Cloud specific instructions

This is a pure Go library (Bloom filter). No external services, databases, or Docker required.

- **Test:** `go test -v ./...`
- **Lint:** `go vet ./...`
- **Dependencies:** managed via `go.mod`/`go.sum`; run `go mod tidy` if adding imports.
- The module targets `go 1.13` but builds fine with newer Go versions available in the environment.
- `go.sum` may need `go mod tidy` after a fresh clone if transitive dependency hashes are incomplete.
