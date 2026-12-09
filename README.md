<div align="center">

# 🐳 ooni-cli-docker

**A hardened, multi-arch Alpine image for the OONI Probe CLI — compiled from upstream source, consent-gated, and scheduled to run network measurements unattended.**

non-root (UID/GID 1000) · read-only filesystem capable · 7 platforms · automatic Trivy/Copa CVE rebuilds

[![Docker Image Size](https://img.shields.io/docker/image-size/whn0thacked/ooniprobe?style=for-the-badge&logo=docker&logoColor=white&color=blue)](https://hub.docker.com/r/whn0thacked/ooniprobe)
[![Docker Pulls](https://img.shields.io/docker/pulls/whn0thacked/ooniprobe?style=for-the-badge&logo=docker&logoColor=white)](https://hub.docker.com/r/whn0thacked/ooniprobe)
[![Architecture](https://img.shields.io/badge/arch-multi--arch%20%C2%B7%207%20platforms-important?style=for-the-badge)](#-image-tags)
[![Security: non-root](https://img.shields.io/badge/security-non--root-success?style=for-the-badge)](#-security-hardening)
[![Informed consent required](https://img.shields.io/badge/informed__consent-required-critical?style=for-the-badge)](#-important-notice)
[![Upstream](https://img.shields.io/badge/upstream-OONI%20Probe%20CLI-orange?style=for-the-badge)](https://github.com/ooni/probe-cli)

[Docker Hub](https://hub.docker.com/r/whn0thacked/ooniprobe) · [Quick Start](#-quick-start) · [Configuration](#-configuration) · [Architecture](#-architecture) · [Security](#-security-hardening) · [Build](#-building-from-source)

</div>

---

## 📑 Table of Contents

- [Important Notice](#-important-notice)
- [Architecture](#-architecture)
- [Project Structure](#-project-structure)
- [Features](#-features)
- [Image Tags](#-image-tags)
- [Installation](#-installation)
- [Quick Start](#-quick-start)
- [Configuration](#-configuration)
- [Usage](#-usage)
- [Security Hardening](#-security-hardening)
- [Building from Source](#-building-from-source)
- [Testing](#-testing)
- [Troubleshooting](#-troubleshooting)
- [License](#-license)
- [Useful Links](#-useful-links)

---

## ⚠️ Important Notice

**OONI Probe is network measurement software. Running it sends traffic from your connection to the sites and services it tests, and — if you enable uploads — publishes the resulting reports to OONI. In some countries and on some networks this activity can be monitored, blocked, or illegal.**

Read the official risk model before you run anything: <https://ooni.org/about/risks/>.

This image turns that decision into a hard gate. `scripts/probe.sh` refuses to start unless the environment variable `informed_consent` is exactly `true`; there is no flag that skips the check:

```text
[...] [ooniprobe-runner] [ERROR] INFORMED CONSENT REQUIRED
[...] [ooniprobe-runner] [ERROR] Set 'informed_consent=true' to confirm you understand
[...] [ooniprobe-runner] [ERROR] the risks of running OONI Probe.
[...] [ooniprobe-runner] [ERROR] Please read: https://ooni.org/about/risks/
```

`upload_results` controls publication: with the default `false`, measurement reports stay on the `/data` volume; with `true`, they are uploaded to OONI's collectors. The measurements themselves are made from your network either way.

**You are responsible** for compliance with local law and for how you deploy this container.

---

## 🗺️ Architecture

```mermaid
flowchart TB
    subgraph CI["GitHub Actions"]
        Check["Resolve ooni/probe-cli release<br/>latest via API or manual input"] --> Exists{"Tag already<br/>on Docker Hub?"}
        Exists -- no --> Buildx["buildx + QEMU<br/>7 linux platforms"]
        Exists -- yes --> Skip["Skip build"]
        Buildx --> Scan["Trivy SARIF to Security tab<br/>Copa patch, amd64, best-effort"]
        Scan --> Publish["Push latest and version tags"]
    end

    subgraph Image["Dockerfile — two stages"]
        Builder["builder: golang:1.24-alpine<br/>git clone --depth 1 --branch OONI_VERSION<br/>CGO_ENABLED=1, static link, -trimpath"] --> Runtime["runtime: alpine:latest<br/>tini, su-exec, ca-certificates, tzdata<br/>user ooni 1000:1000"]
    end

    Buildx --> Builder
    Publish --> Hub[("Docker Hub<br/>whn0thacked/ooniprobe")]

    subgraph Container["Container runtime"]
        Entry["docker-entrypoint.sh<br/>repair volume ownership, drop to UID 1000"] --> Runner["probe.sh<br/>consent gate, config.json, scheduler"]
        Runner --> Probe["ooniprobe run unattended<br/>or run websites --input-file=urls.txt"]
    end

    Hub --> Entry
    Runner --> Config[("/config<br/>config.json, urls.txt")]
    Runner --> Data[("/data<br/>last_run, probe.pid, XDG state")]
    Probe --> Net["Network measurements<br/>optional upload to OONI"]
```

Two moving parts: a CI pipeline that rebuilds the image when upstream `ooni/probe-cli` publishes a release, and a runtime that wraps a single static `ooniprobe` binary in a consent gate, a config generator, and a resume-aware scheduler.

---

## 📂 Project Structure

```text
ooni-cli-docker/
├── Dockerfile                          # Two-stage build: golang:1.24-alpine → alpine:latest
├── README.md                           # This document
├── scripts/
│   ├── docker-entrypoint.sh            # Volume permission repair, privilege drop via su-exec
│   └── probe.sh                        # Consent gate, config generation, scheduling loop
└── .github/
    └── workflows/
        ├── auto-build.yml              # Upstream check, 7-platform build, Trivy, Copa
        └── security-patch.yml          # Daily CVE scan, patch-tag rebuild
```

There is no OONI source in this repository: the builder stage clones `ooni/probe-cli` at the selected tag and compiles `./cmd/ooniprobe` from it. The repository contains no `LICENSE` file — see [License](#-license).

---

## ✨ Features

- **🔐 Security:** Runs as non-root (UID/GID 1000), supports a `read_only` filesystem, starts under `tini` as PID 1, and drops privileges through `su-exec`.
- **🏗 Multi-arch:** Published for `amd64`, `arm64`, `arm/v7`, `arm/v6`, `386`, `ppc64le`, and `s390x` — Raspberry Pi, ARM SBCs, and VPS hosts included.
- **🔄 Automation:** Built-in runner for periodic test execution with resume support: a restart inside the configured interval waits for the remainder instead of re-measuring immediately.
- **💾 Persistence:** Persists configuration, the last successful run timestamp, and the OONI home directory across restarts on the `/data` volume.
- **🧠 Smart execution:** Supports both full test suites (`unattended`) and specific site lists (`urls.txt`), with website category filtering and an optional runtime cap.
- **🕒 Correct time handling:** Mount `/etc/localtime` and `/etc/timezone` read-only so logs and measurement timestamps match the host clock.
- **📉 Minimal footprint:** The runtime stage is Alpine plus `tini`, `su-exec`, CA certificates, and tzdata; the example deployment caps the container at 0.10 CPU and 256 MB.
- **🩺 Healthcheck and patching:** A built-in `HEALTHCHECK` probes `ooniprobe -version`; CI scans each published image with Trivy and rebuilds daily when fixable OS CVEs exist.

---

## 🏷 Image Tags

Every platform tag is a **multi-arch manifest** covering `amd64`, `arm64`, `arm/v7`, `arm/v6`, `386`, `ppc64le`, and `s390x`.

| Tag | Platforms | Description |
|---|---|---|
| `latest` | all 7 | Tracks the newest `ooniprobe-cli` release. Rebuilt by the scheduled workflow. |
| `vX.Y.Z` (e.g. `v3.29.0`) | all 7 | Pinned to a specific ooniprobe version. Recommended for reproducibility. |
| `vX.Y.Z-patch.YYYYMMDD` | all 7 | Security rebuild produced by `security-patch.yml` when fixable OS CVEs are found. |
| `vX.Y.Z-copa` | `amd64` | Best-effort Copa-patched variant of the matching version; published only when Copa succeeds. |

```yaml
# Always up to date (recommended for most users):
image: whn0thacked/ooniprobe:latest

# Pinned to a specific version:
image: whn0thacked/ooniprobe:v3.29.0
```

> **Tip:** The `latest` tag is ideal for a "set it and forget it" deployment.
> Use `vX.Y.Z` tags when you need a guaranteed reproducible environment.

**Upstream tracking, verified 2026-12-09:** the newest tag on Docker Hub is `v3.29.0-patch.20260311` (pushed 2026-03-11), while upstream `ooni/probe-cli` is at `v3.31.1`. The scheduled build has not published a newer tag since March, so `latest` currently resolves to the `v3.29.0` family.

If you need a newer upstream release, run **Actions → Build & Push → Run workflow** with `version` set to the desired tag. One constraint to check first: the builder stage pins `golang:1.24-alpine`, and upstream raises its Go directive over time (`v3.29.0` declares `go 1.24.1`; `v3.31.1` declares `go 1.27.0`), so a tag whose `go.mod` needs a newer toolchain also needs that base image bumped in the Dockerfile.

---

## 📦 Installation

The image is published on Docker Hub as `whn0thacked/ooniprobe`.

```bash
docker pull whn0thacked/ooniprobe:latest
```

The container expects two writable volumes and runs as UID/GID `1000`. Create the host directories first and give them to that user:

```bash
mkdir -p config data
sudo chown -R 1000:1000 config data
```

A minimal `docker run` — note that it will not start without the consent variable:

```bash
docker run -d --name ooniprobe \
  --restart unless-stopped \
  -e informed_consent=true \
  -e upload_results=true \
  -e sleep=true \
  -v "$PWD/config:/config" \
  -v "$PWD/data:/data" \
  -v /etc/localtime:/etc/localtime:ro \
  -v /etc/timezone:/etc/timezone:ro \
  --read-only \
  --tmpfs /tmp:rw,nosuid,nodev,noexec,size=16m \
  --security-opt no-new-privileges:true \
  --cap-drop ALL --cap-add CHOWN --cap-add SETUID --cap-add SETGID \
  whn0thacked/ooniprobe:latest
```

The `docker compose` configuration below is the recommended way to run it: it carries the same hardening plus resource limits and log rotation.

---

## 🚀 Quick Start

We strongly recommend using **Docker Compose** for easy management and security configuration.

### 1. Prepare Directories

Since the container runs as user `1000`, create the folders beforehand and set ownership to avoid permission errors (especially on Linux):

```bash
mkdir -p config data
sudo chown -R 1000:1000 config data
```

### 2. Configuration File

Create a `docker-compose.yml` file:

```yaml
services:
  ooniprobe:
    image: whn0thacked/ooniprobe:latest
    container_name: ooniprobe
    restart: unless-stopped

    environment:
      # MANDATORY: Consent confirmation
      informed_consent: "true"

      # Operational settings
      upload_results: "true"           # Upload reports to OONI
      sleep: "true"                    # Infinite loop (daemon mode)
      seconds_between_tests: "21600"   # Interval (sec) = 6 hours

    volumes:
      # Data and configs
      - ./config:/config
      - ./data:/data
      # Time sync with host (critical for correct logs)
      - /etc/localtime:/etc/localtime:ro
      - /etc/timezone:/etc/timezone:ro

    # Hardening (Security improvements)
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    cap_add:
      - CHOWN
      - SETUID
      - SETGID
    read_only: true
    tmpfs:
      - /tmp:rw,nosuid,nodev,noexec,size=16m

    # Resource limits (optional but recommended)
    deploy:
      resources:
        limits:
          cpus: "0.10"
          memory: 256M

    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
```

### 3. Start

```bash
docker compose up -d
```

View logs: `docker compose logs -f`

On the first run the container generates `/config/config.json`, executes the measurement suite, and — if the probe exits successfully — writes `/data/last_run`. With `sleep: "true"` it then repeats every `seconds_between_tests` seconds.

---

## ⚙️ Configuration

### Environment Variables

| Variable | Mandatory | Default | Description |
|---|:---:|---|---|
| `informed_consent` | **Yes** | — | Set to `true` to consent to risks. Container will not start without this. |
| `upload_results` | No | `false` | Upload measurement results to OONI servers. |
| `sleep` | No | `false` | `true` = Daemon mode (repeat every N sec). `false` = Single run and exit. |
| `seconds_between_tests` | No | `21600` | Pause between test runs (in seconds). |
| `websites_max_runtime` | No | `0` | Time limit for the websites test (seconds, `0` = unlimited). |
| `websites_enabled_category_codes` | No | — | CSV list of website category codes (e.g., `NEWS,ANON,MMED`). |
| `args` | No | `unattended` | Arguments for `ooniprobe` (if `urls.txt` is not used). |
| `DEBUG` | No | `0` | Set to `1` to enable verbose debug logging in the runner script. |

Boolean variables accept only `true` or `false` and integer variables only digits; the runner exits on any other value. `args` is appended verbatim to the `websites` subcommand when `/config/urls.txt` exists, so leave it unset in that mode.

### Advanced / Entrypoint Variables

These control startup behavior in `docker-entrypoint.sh`:

| Variable | Default | Description |
|---|---|---|
| `AUTO_FIX_PERMS` | `true` | Attempt to fix volume ownership on startup. |
| `AUTO_CHOWN_RECURSIVE` | `false` | If `true`, recursively chown volumes (can be slow on large datasets). |
| `FAIL_ON_PERMS` | `true` | Exit with error if XDG directories cannot be created. |

### Volumes

| Container Path | Purpose |
|---|---|
| **`/config`** | `config.json` is generated here. You can also place an optional `urls.txt` here. |
| **`/data`** | Stores runner state (`last_run`, `probe.pid`), XDG caches, and the OONI home directory. |

### Container Defaults

| Setting | Value |
|---|---|
| `ENTRYPOINT` | `/sbin/tini -- /docker-entrypoint.sh` |
| `CMD` | `/bin/sh /app/probe.sh` |
| `HOME` | `/data` (`XDG_CACHE_HOME`, `XDG_CONFIG_HOME`, `XDG_DATA_HOME` nested under it) |
| `HEALTHCHECK` | `ooniprobe -version` every 60 s, 10 s timeout, 3 retries, 10 s start period |
| User | `ooni`, UID/GID `1000` by default (`UID`, `GID`, `USERNAME` build args) |

---

## 🧠 Usage

The `/app/probe.sh` script manages the container behavior:

1.  **Validation:** Checks informed consent, validates all env variables, verifies the binary exists and is executable.
2.  **Config Generation:** Creates `/config/config.json` based on ENV variables.
3.  **Resume Support:** Reads `/data/last_run` timestamp. If the interval hasn't elapsed since the last successful run (e.g., after a container restart), the runner waits for the remaining time instead of re-running immediately.
4.  **Mode Selection:**
    *   If `/config/urls.txt` exists ➔ runs checks for specific sites:
        `ooniprobe run websites --input-file=/config/urls.txt`
    *   Else ➔ runs the full automatic test suite:
        `ooniprobe run unattended`
5.  **Loop:** If `sleep=true`, sleeps for the configured interval and repeats from step 3. If `sleep=false`, the container exits after a single run.
6.  **Signal Handling:** Gracefully handles `SIGTERM`/`SIGINT` — stops the running probe child process and cleans up the PID file.

Two behaviors worth knowing before you rely on the schedule:

- **`sleep=false` plus a recent `last_run` means no measurement.** On startup the runner computes the remaining interval first; if the interval has not elapsed and sleeping is disabled, it logs `Interval not reached and sleep disabled. Exiting.` and exits successfully without running a test.
- **`/data/last_run` is written only after a successful run**, so a failed measurement is retried on the next start instead of being suppressed for a full interval.

To run a specific site list, mount a `urls.txt` into `/config`; to inspect the generated configuration, read `/config/config.json` after the first start.

---

## 🛡️ Security Hardening

The image and the examples in this README apply the following measures:

| Measure | Description |
|---|---|
| **Non-root runtime** | The entrypoint starts as root only long enough to repair volume ownership, then `exec`s the runner as UID/GID `1000` through `su-exec`. |
| **Minimal capabilities** | `cap_drop: ALL`; `CHOWN` is needed only for the permission repair, `SETUID`/`SETGID` only for the privilege drop. |
| **Read-only root filesystem** | `read_only: true` is supported because the image routes the home directory and all persistent state to `/config` and `/data`, and the examples provide a `/tmp` tmpfs for scratch space. |
| **No privilege escalation** | `no-new-privileges:true` blocks setuid/setgid abuse. |
| **Hardened tmpfs** | `/tmp` is mounted `nosuid,nodev,noexec` with a 16 MB cap in the examples. |
| **Resource limits** | The compose example caps CPU and memory to keep the measurement load predictable. |
| **Static binary** | `ooniprobe` is built with `CGO_ENABLED=1`, external static linking, and `-trimpath`. |
| **Healthcheck** | The container reports unhealthy if `ooniprobe -version` stops working. |
| **Vulnerability scanning** | Every build is scanned with Trivy; SARIF results go to the repository's GitHub Security tab. |
| **Automated patching** | `security-patch.yml` rebuilds multi-arch images and tags them `-patch.YYYYMMDD` when fixable OS CVEs exist; Copa adds an `amd64` best-effort patched variant. |
| **Log rotation** | The compose example caps the json-file log at 3 × 10 MB. |

The container still needs outbound network access to perform measurements. Isolation, egress policy, and which tests you run are deployment decisions this image does not make for you.

---

## 🛠️ Building from Source

```bash
# Build for current architecture (latest ooniprobe version)
docker build -t ooniprobe:local .

# Build with a specific ooniprobe version
docker build --build-arg OONI_VERSION=v3.29.0 -t ooniprobe:v3.29.0 .

# Multi-arch build (requires docker buildx)
docker buildx build \
  --platform linux/amd64,linux/arm64,linux/arm/v7,linux/arm/v6,linux/386 \
  -t whn0thacked/ooniprobe:latest \
  --push .
```

The builder stage runs on the target architecture under QEMU (no `--platform=$BUILDPLATFORM` override), which is what allows CGO and a fully static external link. Builds therefore take longer on non-native platforms.

### Build Arguments

| ARG | Default | Description |
|---|---|---|
| `OONI_VERSION` | *(empty = latest)* | ooniprobe-cli git tag to build (e.g., `v3.29.0`). When empty, fetches the latest release automatically. |
| `UID` | `1000` | UID of the runtime user. |
| `GID` | `1000` | GID of the runtime user. |
| `USERNAME` | `ooni` | Name of the runtime user. |

`auto-build.yml` builds seven platforms (`linux/amd64`, `linux/arm64`, `linux/arm/v7`, `linux/arm/v6`, `linux/386`, `linux/ppc64le`, `linux/s390x`), attaches SBOM and provenance attestations, pushes, and then inspects the resulting manifest. `security-patch.yml` rebuilds the same platform matrix when fixable OS CVEs are found and re-scans the result before the patched SARIF report is uploaded.

---

## 🧪 Testing

This repository ships no test suite of its own. Correctness is enforced by the build and by runtime smoke checks:

```bash
# Build locally
docker build --build-arg OONI_VERSION=v3.29.0 -t ooniprobe:test .

# The bundled binary answers
docker run --rm ooniprobe:test ooniprobe -version

# The consent gate must refuse to run without the variable
docker run --rm ooniprobe:test; echo "exit=$?"   # expect exit=1 and INFORMED CONSENT REQUIRED

# The healthcheck command itself
docker run --rm --entrypoint /bin/sh ooniprobe:test -c 'ooniprobe -version'
```

A real measurement run is heavier: `ooniprobe run unattended` executes the full suite and can take a long time on a slow link. For a first check, use a single run with logs in the foreground:

```bash
docker run --rm -it \
  -e informed_consent=true -e sleep=false -e upload_results=false \
  -v "$PWD/config:/config" -v "$PWD/data:/data" \
  whn0thacked/ooniprobe:latest
```

CI provides the regression signal that matters for this repository: the multi-arch build must succeed for every platform, the Trivy SARIF upload must complete, and the security workflow re-verifies the patched image with a fresh scan before it is reported.

---

## 🔧 Troubleshooting

| Symptom | Solution |
|---|---|
| `Permission denied` on `/config` or `/data` | `sudo chown -R 1000:1000 ./config ./data` |
| Container is `unhealthy` | Run `docker exec ooniprobe ooniprobe -version` to verify the binary |
| Container exits immediately | Ensure `informed_consent: "true"` is set. For daemon mode, also set `sleep: "true"` |
| Container exits 0 without measuring | `sleep` is `false` and `/data/last_run` is newer than `seconds_between_tests`; use `sleep: "true"` or wait out the interval |
| Tests don't start | Check logs: `docker compose logs ooniprobe` |
| Measurements fail on a restricted network | OONI Probe tests can be blocked; see <https://ooni.org/about/risks/> and the run logs before changing anything |

---

## 📄 License

This repository contains **no `LICENSE` file**, and GitHub reports no detected license for it. The Dockerfile, the scripts in `scripts/`, and the workflows are therefore not accompanied by an explicit license grant.

The image bundles the **OONI Probe CLI**, built from [`ooni/probe-cli`](https://github.com/ooni/probe-cli), which is licensed **GNU GPL v3.0** (verified through the GitHub API on 2026-12-09).

The Dockerfile's OCI label `org.opencontainers.image.licenses="BSD-3-Clause"` does **not** match the GPL-3.0 license of the bundled binary; read it as inaccurate metadata rather than as the license of this repository.

OONI Probe is a project of the [Open Observatory of Network Interference](https://ooni.org/). This image is an independent packaging effort and is not published by OONI.

---

## 🔗 Useful Links

- **CLI Source Code:** [github.com/ooni/probe-cli](https://github.com/ooni/probe-cli)
- **OONI Documentation:** [ooni.org/support/ooni-probe-cli](https://ooni.org/support/ooni-probe-cli/)
- **Risk Information:** [ooni.org/about/risks](https://ooni.org/about/risks/)
- **Docker Hub:** [hub.docker.com/r/whn0thacked/ooniprobe](https://hub.docker.com/r/whn0thacked/ooniprobe)
- **Repository:** [github.com/4q4r/ooni-cli-docker](https://github.com/4q4r/ooni-cli-docker)
