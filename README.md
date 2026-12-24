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
