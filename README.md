
AI content: to be reviewed.

---
# mise-config

Self-bootstrapping `mise` configuration that automatically detects the machine's OS/distro (`ubuntu`, `darwin`), architecture (`macos-arm64`, `macos-x64`), and normalized hostname (e.g., `mozo-2.local` → `mozo`) to apply layered system packages, tools, repositories, and dotfiles.

## How It Works

1. **Installs `mise`** to `~/.local/bin/mise` if not already present.
2. **Installs Xcode Command Line Tools** headlessly on fresh macOS machines so `git` and compilers are ready immediately.
3. **Adopts this repository** directly into `${XDG_CONFIG_HOME:-$HOME/.config}/mise`.
4. **Configures `miserc.local.toml`** idempotently with `env = ["<distro>", "<hostname>"]` (preserving any existing local environments), paired with `auto_env = true` in `miserc.toml` for OS/architecture detection (`linux`, `macos`, `macos-arm64`, `macos-x64`).
5. **Runs `mise bootstrap`** to install Homebrew (macOS ARM), MacPorts (macOS Intel), `apt` packages (Ubuntu), tools, repositories (including `zsh-config`), and dotfiles.

## Fresh System Prerequisites

### All Systems
* **`sudo` privileges** — Required for installing system packages (`softwareupdate` / Homebrew / MacPorts on macOS, `apt` on Ubuntu).
* **SSH key or GitHub auth** *(private repos only)* — Must be configured before running the bootstrap if cloning over SSH.

### macOS (Apple Silicon & Intel)
* **Zero manual prerequisites** — `curl` is preinstalled, and `bootstrap.sh` automatically installs Xcode Command Line Tools (`git`), Homebrew (`arm64`), and MacPorts (`x86_64`).

### Ubuntu (Desktop & Server)
* **`curl` and `git`** — Preinstalled on standard Ubuntu images. On minimal cloud/container images where either is missing, install them first:
  ```sh
  sudo apt update && sudo apt install -y curl git
  ```

## Usage on a New Machine

### Public Repo (One-Line Install)
```sh
curl -fsSL https://githubusercontent.com<your-user>/mise-config/main/bootstrap.sh | sh
```


### Private Repo (Clone First via SSH)
```sh
git clone git@github.com:<your-user>/mise-config.git "\({XDG_CONFIG_HOME:-\)HOME/.config}/mise"
"\({XDG_CONFIG_HOME:-\)HOME/.config}/mise/bootstrap.sh"
```

### Updating an Existing Machine
Because `bootstrap.sh` is idempotent, you can re-run it at any time—or pull updates directly via `mise`:
```sh
mise bootstrap --update
```

## Directory Layout

* `miserc.toml` — Enables `auto_env = true` so `mise` detects `linux`, `macos`, `macos-arm64`, and `macos-x64`.
* `miserc.local.toml` — Untracked (`*.local.toml`); generated per machine with `env = ["<distro>", "<host>"]`.
* `conf.d/` — Modular configs loaded in alphabetical order (supports `<name>.<env>.toml` suffixes such as `001-homebrew.macos-arm64.toml` and `001-macports.macos-x64.toml`).

---
OLDER
---

# mise-config

Self-bootstrapping `mise` configuration that automatically detects the machine's OS/distro (`ubuntu`, `macos`), architecture (`macos-arm64`, `macos-x64`), and normalized hostname (e.g., `mozo-2.local` → `mozo`) to apply layered system packages, tools, repositories, and dotfiles.

## How It Works

1. **Installs `mise`** to `~/.local/bin/mise` if not already present.
2. **Installs Xcode Command Line Tools** headlessly on fresh macOS machines so `git` and compilers are ready immediately.
3. **Adopts this repository** into `~/.config/mise` and creates a convenience symlink at `~/repos/mise-config`.
4. **Configures `miserc.local.toml`** idempotently with `env = ["<distro>", "<hostname>"]` (preserving any existing local environments), paired with `auto_env = true` in `miserc.toml` for architecture detection (`macos-arm64`, `macos-x64`).
5. **Runs `mise bootstrap`** to install Homebrew (macOS ARM), MacPorts (macOS Intel), `apt` packages (Ubuntu), tools, repositories (including `zsh-config`), and dotfiles.

## Fresh System Prerequisites

### All Systems
* **`sudo` privileges** — Required for installing system packages (`softwareupdate` / Homebrew / MacPorts on macOS, `apt` on Ubuntu).
* **SSH key or GitHub auth** *(private repos only)* — Must be configured before running the bootstrap if cloning over SSH.

### macOS (Apple Silicon & Intel)
* **Zero manual prerequisites** — `curl` is preinstalled, and `bootstrap.sh` automatically installs Xcode Command Line Tools (`git`), Homebrew (`arm64`), and MacPorts (`x86_64`).

### Ubuntu (Desktop & Server)
* **`curl` and `git`** — Preinstalled on standard Ubuntu images. On minimal cloud/container images where either is missing, install them first:
  ```sh
  sudo apt update && sudo apt install -y curl git
  ```

## Usage on a New Machine

### Public Repo (One-Line Install)
```sh
curl -fsSL https://raw.githubusercontent.com/heckman/mise-config/main/bootstrap | sh
```

### Updating an Existing Machine
Because `bootstrap.sh` is idempotent, you can re-run it at any time—or pull updates directly via `mise`:
```sh
mise bootstrap --update
```

## Directory Layout

* `miserc.toml` — Enables `auto_env = true` so `mise` detects `macos-arm64` / `macos-x64`.
* `miserc.local.toml` — Untracked (`*.local.toml`); generated per machine with `env = ["<distro>", "<host>"]`.
* `conf.d/` — Modular configs loaded in alphabetical order (supports `<name>.<env>.toml` suffixes such as `001-homebrew.macos-arm64.toml` and `001-macports.macos-x64.toml`).


---

# mise-config

Personal [mise-en-place](https://mise.jdx.dev) configuration and machine bootstrap setup for macOS and Linux.

This repository manages global tool versions, environment settings, repository cloning, and dotfile linking on new and existing machines.

## Bootstrap

Bootstrap a fresh macOS or Linux machine with `mise`, dotfiles, repositories, and development tools.

### 1. Dependencies
* **macOS:** Install Xcode Command Line Tools:
  ```sh
  xcode-select --install
  ```
* **Linux:** Ensure `ca-certificates`, `curl`, `git`, `ssh`, `ssh-keyscan`, `grep`, `tar`, `awk`, `sed`, `tr`, `hostname`, and `sha256sum` (or `shasum`) are installed.
* **Ubuntu / Debian:**
  ```sh
  sudo apt-get update && sudo apt-get install \
      -y --no-install-recommends \
      ca-certificates curl git openssh-client \
      grep tar mawk sed coreutils hostname
  ```

### 2. Credentials
Create `~/.ssh` and add your credentials before running the script:

- `~/.ssh/id_ed25519`: a private SSH key registered with GitHub,
  which is only required if cloning private repositories.
- `~/.ssh/tokens`, which should export a GitHub Personal Access Token to avoid GitHub API rate limits:
  ```sh
  export GITHUB_TOKEN="ghp_yourtokenhere"
  ```

### 3. Run
Fetch and run `bootstrap` on a fresh machine, without cloning this repo—that will be done automagically.

```sh
curl -fsSL https://githubusercontent.com/heckman/mise-config/main/bootstrap | sh
```

If the repo is already cloned, you can just run `./bootstrap` directly. It will clone itself into `~/repos/mise-config` unless `REPO_DIR` is set to something else.

#### Per-Machine Hostname Environment
On first run, `bootstrap` normalizes the machine's short hostname to `~/.config/mise/miserc.local.toml` (ignored by git). If `miserc.local.toml` already exists, the hostname must be added manually in `env = [...]` to take advantage of host-dependent configurations.
