---
trigger: always_on
---

# Container Environment

- **Go Cache, tmpfs & Toolchain**: `/home/agy/.cache` (512 MB) and `/tmp` (1 GB) are size-limited tmpfs mounts; keep `GOCACHE=/home/agy/.local/go/cache` and `GOTMPDIR=/home/agy/.local/go/tmp` (on persistent `/home/agy/.local`) so large builds/tests and `go run` avoid `no space left on device` or `noexec` failures (or build binaries to an executable path). `go test -race ./...` works; `docker`, `golangci-lint`, `govulncheck`, `semgrep`, and `gitleaks` are not installed.
