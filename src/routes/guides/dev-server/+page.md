---
title: Dev server
description: How to configure a Linux dev server.
---

## Ubuntu server

### Local installation

By default, the Ubuntu server installer locks the root account and forces you to create a normal
user with sudo privileges. This is good security, so don't try to bypass it.

When prompted to install OpenSSH, check the box that lets you SSH into the server with a username
and password. Once the server is installed and ready, run this command on your local dev machine to
copy your public SSH key to the server:

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub username@server_ip_address
```

On your local dev machine, add this to `~/.ssh/config`:

```bash
Host <hostname>
  HostName <local-ip-address>
  User <username>
  IdentityFile ~/.ssh/id_ed25519
  IdentitiesOnly yes
```

Then check that you can connect with `ssh <hostname>`.

### Hetzner

Hetzner creates an Ubuntu server for you with root access over SSH, using the public key you provide
in the dashboard. Many people run their remote dev server as root, but don't follow their example.
Instead, SSH into your server as root and create a new user with a username and password:

```bash
sudo adduser <username>
```

Give that user `sudo` privileges:

```bash
sudo usermod -aG sudo <username>
```

On your local dev machine, run:

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub <username>@<server-ip-address>
```

Next, SSH into the server as the new user and run `sudo -v` to verify that the user has `sudo`
privileges.

Because the Hetzner base image is set up with an SSH key, the root user can't log in with a username
and password. That's good enough protection to keep root SSH login enabled, in case you need to
recover the server.

### Maintenance

Run these two commands regularly:

```bash
sudo apt update
sudo apt upgrade
```

## Install Homebrew

SSH into the server and run the official installation script from https://brew.sh/. A successful
installation ends with a list of next steps:

```bash
==> Next steps:
- Run these commands in your terminal to add Homebrew to your PATH:
    echo >> /home/thilo/.bashrc
    echo 'eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv bash)"' >> /home/thilo/.bashrc
    eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv bash)"
- Install Homebrew's dependencies if you have sudo access:
    sudo apt-get install build-essential
  For more information, see:
    https://docs.brew.sh/Homebrew-on-Linux
- Run brew help to get started
- Further documentation:
    https://docs.brew.sh
```

Run `brew doctor` to verify that Homebrew is installed correctly. Run `brew analytics off` to turn
off analytics permanently.

## Git

Run:

```bash
brew install git
```

This installs a newer Git that takes precedence over the system Git.

## GitHub CLI

The GitHub CLI handles authentication with GitHub. Run:

```bash
brew install gh
```

Then run:

```bash
gh auth login
```

Choose **Login with a web browser**, then **HTTPS**. Open https://github.com/login/device in a
browser on your local machine, and enter the code shown in the terminal on the dev server. The
GitHub CLI creates a short-lived token that is refreshed every few hours.

## GitHub MCP server

The remote GitHub MCP server requires a personal access token instead of OAuth, and not every
harness expands environment variables in config files—forcing you to hardcode the token and keeping
the config out of version control. Install
[github-mcp-server](https://github.com/github/github-mcp-server) instead; it reads
`GITHUB_PERSONAL_ACCESS_TOKEN` directly:

```bash
brew install github-mcp-server
```

Create a classic GitHub token with at least `repo` scope (plus any others you need, e.g.,
`read:packages` and `write:packages`) and export it in `~/.bashrc` as
`GITHUB_PERSONAL_ACCESS_TOKEN`. Keep that exact name—`GH_TOKEN` and `GITHUB_TOKEN` override the
GitHub CLI's own token. You can reuse `GITHUB_PERSONAL_ACCESS_TOKEN` anywhere else a GitHub access
token is needed.

## OpenCode

Run:

```bash
brew install anomalyco/tap/opencode-v2
```

Clone my OpenCode config from https://github.com/maiertech/opencode to `~/.config/opencode`, then
run:

```bash
opencode service restart
```

OpenCode should now recognize the GitHub MCP server.

Finally, run `/connect` in OpenCode to connect your OpenCode account and Go subscription.

## Antigravity

Because the [Antigravity CLI](https://antigravity.google/product/antigravity-cli/) is closed source,
Homebrew only distributes it as a macOS cask. On Linux, install it manually:

```bash
curl -fsSL https://antigravity.google/cli/install.sh | bash
```

Then add it to your `PATH`:

```bash
echo 'export PATH="/home/thilo/.local/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc
```

Clone my Antigravity CLI config from https://github.com/maiertech/antigravity to `~/.gemini/config`.

## Git config

Create `~/.gitconfig` with the following content:

```toml
[user]
	name = <firstname-lastname>
	email = <email>

[init]
	defaultBranch = main

[pull]
	# Default to rebasing on pulls.
	rebase = true

[fetch]
	# Always prune when fetching (and pulling).
	prune = true

[core]
	editor = nano # zed --wait will not work.

[credential "https://github.com"]
	helper =
	helper = !/home/linuxbrew/.linuxbrew/bin/gh auth git-credential

[credential "https://gist.github.com"]
	helper =
	helper = !/home/linuxbrew/.linuxbrew/bin/gh auth git-credential
```

Check the configuration by running `git config -l` and confirming that `user.email` is correct.

## Node and PNPM

Run:

```bash
brew install node
brew install pnpm
```

So that all projects can access the private GitHub npm registry, add this to `~/.npmrc`:

```bash
//npm.pkg.github.com/:_authToken=${GITHUB_PERSONAL_ACCESS_TOKEN}
```

## Skills

Run `brew install skills` to install the Skills CLI. Read more about how I manage my skills in the
[skills guide](/guides/skills).

## Playwright

To run Playwright on a Linux server with the fonts it needs, run this from within a project that
uses Playwright:

```bash
pnpm exec playwright install --with-deps chromium
```
