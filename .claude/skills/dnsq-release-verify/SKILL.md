---
name: dnsq-release-verify
description: Use after merging a dnsq release-please PR to wait for the release, pull the manifest commit, and test the GHCR CLI and server images locally.
---

# Verify a dnsq release

Set the version once. The git tag has a `v` (`v2.0.1`); image tags do not (`2.0.1`).

```bash
V=2.0.1
```

## 1. Wait for the release run

```bash
gh run list --workflow release.yaml -L 3
gh run watch <run-id> --exit-status
gh run view <run-id> --json jobs --jq '.jobs[]|.name+" "+.conclusion'
```

Pick the run for the release PR's merge commit. `release-please`, `goreleaser` and `update-manifest` must all be `success`. On an ordinary push the last two are skipped, so a green run alone doesn't mean a release. `update-manifest` runs last and pushes a `[skip ci] chore: release manifest for v<version>` commit to `main`.

## 2. Pull the manifest commit

```bash
git pull --ff-only origin main
grep newTag manifests/kustomization/kustomization.yaml
grep 'image:' manifests/install.yaml
```

Both must show the new version. If the pull isn't a fast-forward, stop and report it.

## 3. Check the release and image tags

```bash
gh release view v$V
docker manifest inspect ghcr.io/sunggun-yu/dnsq:$V
docker manifest inspect ghcr.io/sunggun-yu/dnsq-server:$V
docker manifest inspect ghcr.io/sunggun-yu/dnsq:latest
docker manifest inspect ghcr.io/sunggun-yu/dnsq-server:latest
```

Expect amd64 and arm64 for each, and the same digests for `$V` and `latest`.

## 4. Test the CLI image

This needs the Docker daemon. If it isn't running, start Docker Desktop (`open -g -a Docker`) and remember that you did.

```bash
docker pull ghcr.io/sunggun-yu/dnsq:$V
docker run --rm ghcr.io/sunggun-yu/dnsq:$V --version
docker run --rm ghcr.io/sunggun-yu/dnsq:$V google.com www.github.com -n 8.8.8.8 -n 1.1.1.1
docker run --rm ghcr.io/sunggun-yu/dnsq:$V --ipv6 google.com -n 8.8.8.8
```

Without `-n`, the container uses Docker's resolver, whose answers can differ.

## 5. Test the server image

```bash
docker pull ghcr.io/sunggun-yu/dnsq-server:$V
docker run -d --rm --name dnsq-server-test -p 127.0.0.1:18080:8080 ghcr.io/sunggun-yu/dnsq-server:$V
curl -s http://localhost:18080/api/info
curl -s "http://localhost:18080/api/lookup?hosts=google.com,www.github.com&nameservers=8.8.8.8,1.1.1.1&includeDefault=false"
```

`/api/info` must report `$V`. Then open http://localhost:18080 in a browser, run a lookup, and check:

- results render, the footer shows `$V`, and the console has no errors
- cards collapse and expand only from the chevron
- cards reorder only by the drag handle
- header and body text can be selected

## 6. Clean up

```bash
docker stop dnsq-server-test
docker rmi ghcr.io/sunggun-yu/dnsq:$V ghcr.io/sunggun-yu/dnsq-server:$V
```

Remove only these tags; leave other local dnsq images alone. Quit Docker Desktop only if you started it:

```bash
osascript -e 'quit app "Docker"'
```

## Report back

- Result of each release job, and the manifest commit
- Release URL, image tags, architectures, and whether `latest` moved
- CLI and server results, including the architecture that ran locally
- UI checks, with anything not checked
- Cleanup done, and anything left running

If a step fails, stop and report the output. Don't edit the release, tags or notes: release-please and goreleaser own them.
