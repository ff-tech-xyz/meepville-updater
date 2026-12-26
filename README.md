# meepville-updater

MeepVille self-updater release manifest and download host. Game builds are published as assets on this repository's [GitHub Releases](https://github.com/ff-tech-xyz/meepville-updater/releases). The MeepVille game source lives in a separate private repository.

## Manifest URL

The primary manifest is `latest.json` on the `main` branch:

```
https://raw.githubusercontent.com/ff-tech-xyz/meepville-updater/main/latest.json
```

A copy of `latest.json` is also attached to each release. The copy on `main` is the one the updater should read, because it always describes the newest published build.

## Schema

```json
{
  "version": "0.1.0-alpha.2",
  "tag": "v0.1.0-alpha.2",
  "prerelease": true,
  "published_at": "2026-12-26T00:00:00Z",
  "release_url": "https://github.com/ff-tech-xyz/meepville-updater/releases/tag/v0.1.0-alpha.2",
  "notes_url": "https://pyrehaven.xyz/news/meepville-0-1-alpha-2",
  "platforms": {
    "windows": {
      "filename": "MeepVille-0.1-Alpha-2-Windows.exe",
      "url": "https://github.com/ff-tech-xyz/meepville-updater/releases/download/v0.1.0-alpha.2/MeepVille-0.1-Alpha-2-Windows.exe",
      "size": 163019864,
      "sha256": "<sha256 hex>"
    },
    "macos": { "filename": "...", "url": "...", "size": 0, "sha256": "..." },
    "linux": { "filename": "...", "url": "...", "size": 0, "sha256": "..." }
  }
}
```

| Field | Meaning |
|---|---|
| `version` | Game version string, matching the version the game reports. |
| `tag` | Git tag of the GitHub Release that holds the builds. |
| `prerelease` | `true` while the release is a pre-release (alpha builds). |
| `published_at` | UTC ISO-8601 time the manifest was generated. |
| `release_url` | Web page of the GitHub Release. |
| `notes_url` | Release notes on the PyreHaven website. |
| `platforms` | One entry per platform: `windows`, `macos`, `linux`. |
| `platforms.<os>.filename` | Asset file name. |
| `platforms.<os>.url` | Direct download URL of the asset. |
| `platforms.<os>.size` | Exact file size in bytes. |
| `platforms.<os>.sha256` | Lowercase SHA-256 hex digest of the file. The updater should verify this after download. |

## How releases are published

1. Export the Windows, macOS, and Linux builds and record each file's exact byte size and SHA-256.
2. Create a GitHub Release tagged `v<version>` (for example `v0.1.0-alpha.2`) with the three builds attached.
3. Write `latest.json` with the new version, tag, URLs, sizes, and checksums, and attach the same `latest.json` to the release.
4. Commit `latest.json` to `main` so the raw manifest URL serves the new version.
5. Verify without authentication that the raw manifest returns the new JSON and that each asset URL returns HTTP 200 with the expected `content-length`.

Clients compare `version` with their own version, download the asset for their platform, and check `size` and `sha256` before installing.
