# mise-config

Personal [mise-en-place](https://mise.jdx.dev) configuration and machine bootstrap setup for macOS and Linux.

This repository manages global tool versions, environment settings, repository cloning, and dotfile linking on new and existing machines.

## Bootstrap

Bootstrap a fresh macOS or Linux machine with `mise`, dotfiles, repositories, and development tools.

### 1. Dependencies
- **macOS:** Install Xcode Command Line Tools:
  ```sh
  xcode-select --install
  ```
- **Linux:** Ensure `curl`, `git`, `ssh`, `grep`, `tar`, `awk`, and `sha256sum` (or `shasum`) are installed.

### 2. Credentials
Create `~/.ssh` and add your credentials before running the script:

- `~/.ssh/id_ed25519` — a private SSH key registered with GitHub.
- `~/.ssh/tokens` — exporting a GitHub Personal Access Token (avoids GitHub API rate limits):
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
