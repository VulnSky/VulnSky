# VulnSky

**English** | [简体中文](README.zh-CN.md)

VulnSky is a CLI tool for deploying teaching lab targets (vulnerable VMs). It uploads local QCOW2 images to Alibaba Cloud OSS, invokes ECS `ImportImage` to create custom images, and replaces the system disk of a target ECS instance with that image. Uploads, image imports, and ECS reimage operations are recorded in a local SQLite database for easy querying and reuse.

Intended use case: instructors or lab administrators deploying target VMs to public-facing ECS instances, while controlling student access separately via security groups, firewalls, or IP allowlists.

## Features

- **OSS**: list objects (with human-readable sizes), upload QCOW2 files, generate presigned download links, and delete specified objects (`oss rm`).
- **Image**: import ECS custom images from OSS objects (defaulting to the QCOW2 filename), list images (with sizes), check import task status, trace an image back to its source QCOW2, rename images (`image rename`), and delete images (`image rm`).
- **ECS**: list instances, set the default instance, view the current image, start instances, and replace the system disk using an existing image.
- **Deploy**: one-command workflow to upload a local QCOW2, import the image, replace the default ECS system disk, and start the instance (automatically reuses OSS objects with matching SHA256 and existing available images, deduplicates polling status output, retries concurrent conflicts after system disk replacement, and prints the public IP upon completion).
- **Records**: query local upload, image import, and deployment history.
- **Profile**: manage multiple profiles for different Alibaba Cloud accounts or AccessKeys.
- **Shell**: interactive context-aware shell such as `vulnsky/> oss` and `vulnsky/oss> ls`.
- **Version**: outputs binary version, commit hash, and build timestamp for identifying releases.

## Installation & Building

For general use, download the prebuilt archive for your platform from GitHub Releases:

- Windows 10/11: `vulnsky-windows-amd64.zip` or `vulnsky-windows-arm64.zip`
- Debian/Ubuntu/Fedora: `vulnsky-linux-amd64.tar.gz` or `vulnsky-linux-arm64.tar.gz`
- macOS: `vulnsky-darwin-amd64.tar.gz` or `vulnsky-darwin-arm64.tar.gz`

Verify the downloaded archive against the `SHA256SUMS` file included in the release.

For detailed installation, checksum verification, and PATH setup instructions, see [docs/install.md](docs/install.md).

Building from source requires Go 1.26+:

```bash
go build -trimpath -buildvcs=false -ldflags "-s -w" -o dist/vulnsky ./cmd/vulnsky
```

Windows (PowerShell):

```powershell
go build -trimpath -buildvcs=false -ldflags "-s -w" -o dist\vulnsky.exe .\cmd\vulnsky
```

Local multi-platform build:

```bash
./scripts/build-release.sh
```

If Go is not in your `PATH`, specify it via `GO_EXE=/path/to/go ./scripts/build-release.sh` (on Windows PowerShell, run `.\scripts\build-release.ps1`).

If the repository is published to GitHub and you want to support `go install github.com/<owner>/vulnsky/cmd/vulnsky@latest`, update the Go module path to the official repository path first:

```bash
./scripts/set-module-path.sh github.com/<owner>/vulnsky
```

## Initial Configuration

When running a real subcommand for the first time, VulnSky automatically creates default `.env` and `profiles/default.env` templates if they do not exist in the current directory. You can also copy the examples manually:

```bash
cp .env.example .env
cp profiles/default.env.example profiles/default.env
```

Common required settings:

- `ALIBABA_CLOUD_ACCESS_KEY_ID`
- `ALIBABA_CLOUD_ACCESS_KEY_SECRET`
- `ALIBABA_CLOUD_REGION_ID`
- `ALIBABA_OSS_REGION_ID`
- `ALIBABA_OSS_ENDPOINT`
- `ALIBABA_OSS_BUCKET`
- `VULNSKY_DEFAULT_ECS_INSTANCE_ID`

If OSS and ECS share the same AccessKey pair, you can omit `ALIBABA_OSS_ACCESS_KEY_ID` and `ALIBABA_OSS_ACCESS_KEY_SECRET`; VulnSky will reuse `ALIBABA_CLOUD_*`.

Note: `ImportImage` requires the OSS bucket and the ECS image import region to be in the same region (for example, both in `cn-beijing`).

For full configuration options, see [docs/env-reference.md](docs/env-reference.md). For Alibaba Cloud RAM permissions, see [docs/aliyun-permissions.md](docs/aliyun-permissions.md). For common issues, see [docs/troubleshooting.md](docs/troubleshooting.md).

## Common Commands

Check configuration and cloud API connectivity:

```bash
vulnsky doctor
vulnsky doctor --redact
```

Manage profiles:

```bash
vulnsky profile ls
vulnsky profile use default
vulnsky profile show default
```

OSS:

```bash
vulnsky oss ls qcow2/
vulnsky oss upload ~/labs/sample-lab.qcow2 --key qcow2/sample-lab.qcow2
vulnsky oss link qcow2/sample-lab.qcow2 --expires 6h
vulnsky oss rm qcow2/sample-lab.qcow2
vulnsky oss rm qcow2/old-a.qcow2 qcow2/old-b.qcow2 --force
```

Images:

```bash
vulnsky image import qcow2/sample-lab.qcow2 --name sample-lab
vulnsky image status t-xxxxxxxx
vulnsky image ls
vulnsky image source m-xxxxxxxx
vulnsky image rename m-xxxxxxxx new-image-name
vulnsky image rm m-xxxxxxxx
vulnsky image rm m-xxxxxxxx --force
```

ECS:

```bash
vulnsky ecs ls
vulnsky ecs use i-xxxxxxxx
vulnsky ecs current-image
vulnsky ecs reimage m-xxxxxxxx --force-stop
```

One-command deployment of a local QCOW2 to the default ECS instance:

```bash
vulnsky deploy ~/labs/sample-lab.qcow2 --key qcow2/sample-lab.qcow2 --force-stop
```

For Kali / Debian / Ubuntu QCOW2 images, you can explicitly specify the image platform:

```bash
vulnsky deploy ~/labs/kali-linux.qcow2 --key qcow2/kali-linux.qcow2 --platform Debian --force-stop
vulnsky deploy ~/labs/ubuntu-lab.qcow2 --key qcow2/ubuntu-lab.qcow2 --image-name ubuntu-lab --platform Ubuntu --force-stop
```

For Windows / UEFI images, explicitly specify `--os-type`, `--platform`, and `--boot-mode`:

```bash
vulnsky deploy ~/labs/win2019-ad.qcow2 --key qcow2/win2019-ad.qcow2 --image-name win2019-ad --os-type windows --platform "Windows Server 2019" --boot-mode UEFI --force-stop
```

Common Alibaba Cloud `ImportImage` platform values (applicable to both `image import` and `deploy`):

- `--os-type`: `linux` (default), `windows`
- `--boot-mode`: `BIOS`, `UEFI`, `UEFI-Preferred`
- `--platform` (default `Others Linux`):
  - **Linux**: `Others Linux`, `Ubuntu`, `Debian` (for Debian / Kali, etc.), `CentOS`, `CentOS Stream`, `AlmaLinux`, `Rocky Linux`, `RedHat`, `Fedora`, `Fedora CoreOS`, `Aliyun`, `Anolis`, `SUSE`, `OpenSUSE`, `CoreOS`, `Gentoo`, `FreeBSD`, `Kylin`, `UOS`, `Customized Linux`
  - **Windows** (use with `--os-type windows`): `Windows Server 2022`, `Windows Server 2019`, `Windows Server 2016`, `Windows Server 2012`, `Windows Server 2008`, `Windows Server 2003`

Reimage the default ECS instance directly with an existing image:

```bash
vulnsky ecs reimage m-xxxxxxxx --force-stop
vulnsky deploy --image-id m-xxxxxxxx --force-stop
```

View local records:

```bash
vulnsky records uploads
vulnsky records images
vulnsky records deployments
```

Show version:

```bash
vulnsky version
```

Generate shell completion scripts:

```bash
vulnsky completion bash
vulnsky completion zsh
vulnsky completion fish
vulnsky completion powershell
```

## Interactive Shell

Run `vulnsky` or `vulnsky shell` to enter interactive mode:

```text
vulnsky/> help
vulnsky/> oss
vulnsky/oss> ls qcow2/
vulnsky/oss> back
vulnsky/> ecs
vulnsky/ecs> current-image
vulnsky/ecs> exit
```

You can also run root commands directly from within a subcommand context — for example, entering `ecs ls` inside `vulnsky/oss>` executes the root-level `ecs ls` command.

## Releases

Built-in GitHub Actions workflows:

- `.github/workflows/ci.yml`: runs tests, `go vet`, and builds on pushes and pull requests.
- `.github/workflows/release.yml`: builds amd64/arm64 binaries for Windows, Linux, and macOS and publishes a GitHub Release when a `v*` tag is pushed.
- Release artifacts embed version metadata, are packaged as `.zip` for Windows and `.tar.gz` for Linux/macOS, and include `SHA256SUMS`.
- `.github/dependabot.yml`: periodically checks for Go module and GitHub Actions updates.

Before cutting a release locally, you can run:

```bash
./scripts/verify-release.sh
```

See [docs/github-release-checklist.md](docs/github-release-checklist.md) for the full release checklist.

## Security Notes

- Never commit `.env`, `profiles/*.env`, `vulnsky.db`, logs, or `dist/` build artifacts.
- Use a least-privilege RAM user for AccessKeys and rotate credentials regularly.
- Prefer `vulnsky doctor --redact` when filing issues or sharing diagnostic output.
- Reimaging an ECS instance replaces its system disk — make sure the target is a teaching lab instance and never run it against production instances.
- Public network access control is outside VulnSky's scope; configure Alibaba Cloud security groups, firewalls, or IP allowlists separately.

## Dependencies

This project is built with Go and the official Alibaba Cloud SDKs:

- `github.com/alibabacloud-go/ecs-20140526/v4`
- `github.com/alibabacloud-go/sts-20150401/v2`
- `github.com/aliyun/alibabacloud-oss-go-sdk-v2`
