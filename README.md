<!-- KRATE-README-HEADER:START -->
<p align="center">
  <a href="https://github.com/runkrate">
    <img src="https://raw.githubusercontent.com/runkrate/.github/main/assets/logo/logo.png" alt="KRATE" width="128" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/runkrate/krate/stargazers"><img src="https://img.shields.io/github/stars/runkrate/krate?style=flat-square&logo=github" alt="GitHub stars" /></a>
  <a href="https://github.com/runkrate/krate/releases"><img src="https://img.shields.io/github/v/release/runkrate/krate?style=flat-square&label=version" alt="Current version" /></a>
  <a href="https://github.com/runkrate/krate/blob/main/LICENSE"><img src="https://img.shields.io/github/license/runkrate/krate?style=flat-square" alt="License" /></a>
</p>

<p align="center">
  <a href="https://runkrate.com"><img src="https://img.shields.io/badge/Website-runkrate.com-0A66C2?style=flat-square" alt="Website" /></a>
  <a href="https://runkrate.com/docs"><img src="https://img.shields.io/badge/Docs-runkrate.com%2Fdocs-111827?style=flat-square" alt="Docs" /></a>
  <a href="https://github.com/runkrate/hub/issues"><img src="https://img.shields.io/github/issues-search/runkrate/hub?query=is%3Aopen&style=flat-square&label=issues%2FPRs" alt="Open issues and pull requests" /></a>
</p>
<!-- KRATE-README-HEADER:END -->

# KRATE

**Your server. Your apps. One platform.**

KRATE turns a Debian server into a managed home for a media and automation stack.

**Usable KRATE releases are published only from this repository.** Other repositories hold source code or catalogs — they are not alternate installers.

## What is KRATE?

KRATE is a self-hosted platform for managing applications on your own Linux server.

It provides:

- **zen** — CLI for installation, updates, and host administration
- **HarmonyUI** — web interface
- **App catalogs** — **Core**, **community**, and optional **custom** apps
- **Built-in updates** — download, verify, and install releases
- **Bare-metal deployment** — Docker is not required

## Requirements

| Requirement | Support |
| --- | --- |
| **OS** | Debian 13 (trixie) |
| **Architecture** | amd64 |
| **Installation** | Bare metal |
| **Docker** | Not required |

## Installation

### Quick install (recommended)

```bash
curl -fsSL https://raw.githubusercontent.com/runkrate/krate/main/bootstrap.sh | sudo bash
```

The bootstrap script downloads the KRATE package from [GitHub Releases](https://github.com/runkrate/krate/releases), verifies its checksum, and installs it through APT.

For the latest pre-release:

```bash
curl -fsSL https://raw.githubusercontent.com/runkrate/krate/main/bootstrap.sh | sudo bash -s -- --beta
```

That also sets `branch="beta"` in `/root/krate.conf`, so later `zen pull` stays on the beta channel.

After the package is installed, finish first-time setup as root:

```bash
setup --prompt
# Unattended: nano /root/krate.conf && setup --yes
```

See the [documentation](https://runkrate.com/docs) for details.

<details>
<summary><strong>Manual installation</strong></summary>

Prefer the bootstrap above when you can. For a fully manual install, open a root shell first (`sudo -i` or `sudo -s`) and run every step as root.

Pick a release tag from [GitHub Releases](https://github.com/runkrate/krate/releases), then set the variables to match your host and the asset names:

```bash
sudo -i

VERSION=1.2.3          # package version (no leading "v")
TAG=v${VERSION}        # GitHub release tag
CODENAME=trixie
ARCH=amd64

BASE="https://github.com/runkrate/krate/releases/download/${TAG}"
DEB="krate_${VERSION}-${CODENAME}_${ARCH}.deb"

curl -fLO "${BASE}/${DEB}"
curl -fLO "${BASE}/SHA256SUMS"
sha256sum -c --ignore-missing SHA256SUMS

apt-get update
apt-get install -y "./${DEB}"
```

Then finish first-time setup (still as root):

```bash
setup --prompt
# Unattended: nano /root/krate.conf && setup --yes
```

| Channel | Tag pattern | Use when |
| --- | --- | --- |
| Stable | `v1.2.3` | Production |
| Pre-release | `v1.2.3~beta` / similar | Testing |

Each GitHub release also publishes:

| Asset | Purpose |
| --- | --- |
| `CATALOG.json` | Signed host catalog (same file as in the package) |
| `software_catalog.json` | Slim extract for Attune / runkrate.com |
| `krate-release.json` | Platform manifest (`zen pull`) |

</details>

## Updates

```bash
zen pull --check    # report available update without installing
zen pull            # download, verify, and install
```

## What's included

Every KRATE `.deb` includes:

- **zen** / **zenfw** — CLI and runtime
- **setup** — first-time host configuration
- **HarmonyUI** — web dashboard
- **Core application catalog** (`share/applications/core`)
- **Community application catalog** (`share/applications/community`)

Optional **custom** apps stay on the host under `share/applications/custom/` when the license enables `custom_apps`.

Application extensions are distributed separately in [`krate-apps/extensions`](https://github.com/krate-apps/extensions). Vendor binaries used at install time come from [`krate-apps/snapshots`](https://github.com/krate-apps/snapshots).

## Architecture

| Component | Purpose |
| --- | --- |
| **zen** | CLI and day-to-day host operations |
| **HarmonyUI** | Web dashboard |
| **App catalogs** | Core / community / custom definitions |

```text
runkrate/
├── krate      ← distribution / releases  (this repo)
├── console    ← zen / zenfw source
├── setup      ← first-install wizard source
├── web        ← HarmonyUI source
└── docs       ← documentation sources

krate-apps/
├── sources    ← Core apps (authoring)
├── community  ← community apps (authoring)
├── bundle     ← published mirror consumed by the .deb
├── snapshots  ← vendor binary catalog
└── extensions ← optional add-ons (not in the .deb)
```

## Useful links

- [Documentation](https://runkrate.com/docs)
- [Report a bug or suggest a feature](https://github.com/runkrate/hub/issues)
- [Release changelogs](https://github.com/runkrate/docs/tree/main/docs/changelogs)

## Supporting KRATE

KRATE is primarily funded through its paid licenses. Optional one-time contributions are welcome on [Ko-fi](https://ko-fi.com/krate).

More details: [`FUNDING.md`](https://github.com/runkrate/.github/blob/main/FUNDING.md)

## Contributing

Component source lives in sibling repositories. See the [contributing guide](https://github.com/runkrate/docs/blob/main/CONTRIBUTING.md). Bug reports and feature ideas go to [hub](https://github.com/runkrate/hub).

## License

KRATE distribution packages in this repository are licensed under the [BSD 3-Clause License](LICENSE).
