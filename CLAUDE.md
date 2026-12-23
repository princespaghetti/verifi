# verifi

Go CLI that manages one CA bundle in `~/.verifi/` and points developer tools
at it through a generated `env.sh`. See USAGE.md for commands and
PRINCIPLES.md for design. PLAN.md is mostly a record of finished work.

## Commands

- Build: `make build`
- Test: `go test ./...`; one test: `go test -run TestName ./internal/certstore`
- CI also runs `go vet ./...`, `gofmt -s -l .`, `go test -race ./...`,
  `golangci-lint run` and a GoReleaser snapshot build

## Design decisions

- Don't edit users' shell config. Generate `env.sh` and print instructions.
- `init` works offline from the embedded Mozilla bundle.
- No per-tool detection or configuration; environment variables cover it.
- No built-in TLS check: Go's client doesn't prove npm, pip or git will work.
- `bundle update` has no `--check-only`; curl.se has no version API.

## Conventions

- Change metadata through `Store.UpdateMetadata`, which holds the file lock.
  Don't nest calls to it.
- Replace store files with a temp file and rename.
- In `certstore`, do file I/O through the `FileSystem` interface.
- Wrap errors in `VerifiError`; exit with the constants in `internal/errors`.
- Use `filepath.Join` for paths and forward slashes in `env.sh`.
- Generate test certificates at runtime. A hardcoded one expired and broke CI.

## Dependencies and releases

- Keep `go-version` in the workflows at or above the `go` line in `go.mod`;
  setup-go won't download a newer toolchain.
- `v*` tags trigger `release.yml`, which PR CI doesn't run.
