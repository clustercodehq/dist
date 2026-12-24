# ClusterCode `dist`

Public distribution host for **ClusterCode** release binaries, served by GitHub's CDN.

> **This repo holds published files only. Development happens elsewhere.**
> Everything is published automatically by CI from private ClusterCode
> repositories. Do not open PRs against this repo.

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

## claude-plugin

The ClusterCode plugin for Claude Code. Install or update it with
`clustercode plugin install`.

- **`claude-plugin-v<X.Y.Z>`** — a release per version, holding the plugin as a zip.
- **The `claude-plugin` branch** — holds only `marketplace.json`, which names the
  newest zip and its SHA-256. Claude Code reads it from:

  ```
  https://raw.githubusercontent.com/clustercodehq/dist/claude-plugin/marketplace.json
  ```

Each publish uploads the zip first and only then updates `marketplace.json`.
Claude Code checks the zip's SHA-256 before it installs it.
