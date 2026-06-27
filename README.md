# ClusterCode `dist`

Public distribution host for **ClusterCode** release binaries, served by GitHub's CDN.

> **This repo holds release assets only — there is no source code here.**
> Everything is published automatically by CI from the private ClusterCode
> monorepo. Do not open PRs against this repo.

## worker-agent

The `clustercode` CLI downloads the worker-agent binary on demand from this repo's
GitHub Releases.

- **`worker-agent-v<X.Y.Z>`** — an immutable per-version release holding the
  cross-compiled binaries (`clustercode-agent-<os>-<arch>[.exe]`) plus a
  `latest.json` manifest (version + per-platform URL + SHA-256).
- **`worker-agent-latest`** — a mutable pointer release. Its `latest.json` asset
  always describes the newest published version. This is the manifest the CLI
  reads by default:

  ```
  https://github.com/clustercodehq/dist/releases/download/worker-agent-latest/latest.json
  ```

Each publish uploads the versioned release (binaries first) and only then advances
the `worker-agent-latest` pointer, so the manifest never references binaries that
aren't live yet. The CLI verifies every downloaded binary's SHA-256 against the
manifest before running it.
