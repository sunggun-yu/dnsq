# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this is

`dnsq` is a Go DNS lookup tool with two faces built from one binary:

- **CLI** (`dnsq [domains...]`): looks up CNAME → A (and optionally AAAA) records for many domains across one or more nameservers and prints a table per nameserver.
- **Server** (`dnsq server -p 8080`): a Gin REST API plus an embedded static web UI for the same lookups. Useful inside Kubernetes, where results reflect the cluster's DNS rather than a proxied laptop's.

The main use case is comparing records between nameservers/environments to confirm DNS changes have propagated.

## Layout

- `main.go`: entry point. Embeds `static/` via `//go:embed` and declares `version`/`commit`/`date` (set by goreleaser's default ldflags).
- `cmd/root.go`: root Cobra command (CLI lookup) and the CLI table output. Flags: `-n/--nameserver` (repeatable), `-d/--include-default`, `--ipv6`.
- `cmd/server.go`: `server` subcommand.
- `internal/dnslookup/`: core lookup logic on `github.com/miekg/dns`. Reads default nameservers from `/etc/resolv.conf` (falls back to `8.8.8.8:53`), normalizes `host` → `host:53`, follows CNAME chains (max depth 10), 5s timeout per query, queries nameservers concurrently. `*.domain` is probed with a random 8-char subdomain.
- `internal/models/`: shared types `DNSRecord`, `NameserverResult`, `LookupResponse`.
- `internal/server/`: Gin router. Routes: `GET /api/lookup`, `GET /api/info`, `/static/*`; any unmatched path serves the UI.
- `internal/server/handlers/`: HTTP handlers.
- `internal/cli/`: printer interfaces, currently unused.
- `static/`: web UI (`index.html` + assets), embedded into the binary, so restart the server after edits. `assets/css/tailwind.css` is generated from `tailwind-input.css` (Tailwind v4).
- `manifests/`: Kubernetes `install.yaml` and a kustomization. The release workflow updates both.
- `Dockerfile.cli`, `Dockerfile.server`: Alpine images that copy a prebuilt `dnsq` binary (built by goreleaser, not inside Docker).
- `dist/`: goreleaser output, gitignored. Never edit or commit it.

## Common commands

```bash
go build ./...                 # build
go vet ./...                   # static checks
go test ./...                  # tests (none exist yet; add *_test.go next to code)
go run . google.com www.github.com -n 8.8.8.8 -n 1.1.1.1
go run . server -p 8080        # then open http://localhost:8080
curl -s "http://localhost:8080/api/lookup?hosts=google.com&nameservers=8.8.8.8"
```

Lookups need real network DNS. Prefer unit tests that do not hit the network (e.g. `normalizeNameserver`, nameserver list building, handler param parsing), or spin up a local `miekg/dns` test server.

## Conventions and constraints

- **Default nameservers differ:** with custom nameservers, the CLI leaves the system ones out unless `-d` is given; the API adds them unless `includeDefault=false`.
- **API stability:** the `/api/lookup` response shape (`LookupResponse{results: []NameserverResult}`) is the v2 contract. Changing it is a breaking change and needs a major version bump. The web UI in `static/` consumes it, so update both together.
- **CLI and UI parity:** keep the two consistent when changing either.
- **Commits:** use Conventional Commits (`feat:`, `fix:`, `chore(deps):`, `feat!:` for breaking). `CHANGELOG.md` is generated from them by release-please (`.github/workflows/release.yaml`, `release-type: go`, no separate config or manifest file); don't edit it by hand. Use `docs:`/`chore:` for changes that shouldn't trigger a release.
- **Releases:** goreleaser builds binaries for darwin (universal), linux and windows (amd64/arm64), apk/deb/rpm packages, the Homebrew formula (`sunggun-yu/homebrew-tap`), and linux images at `ghcr.io/sunggun-yu/dnsq` and `ghcr.io/sunggun-yu/dnsq-server`.
- **CI:** only a Snyk check runs on PRs; nothing compiles or tests the code. The release workflow runs on pushes to `main`. Run the commands above locally before merging.
- **Dependencies:** Dependabot opens update PRs. Before merging one: `go mod tidy`, `go build ./...`, `go vet ./...`, `go test ./...`, and a quick manual CLI + server smoke test (commands above).
- Keep the Go version in `go.mod` compatible with the one in `release.yaml` (`^1.25`).

## Release workflow

- release-please opens the release PR and writes its version and notes; don't draft or edit them. Squash-merge it to release.
- After merging, verify the release with the `dnsq-release-verify` skill (`.claude/skills/dnsq-release-verify/`).
