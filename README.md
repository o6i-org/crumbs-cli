# Crumbs CLI

Use the Crumbs personal assistant from your terminal or a local AI agent. This repository distributes binaries for macOS and Linux on ARM64 and x86-64.

## Install or update

Check [Releases](https://github.com/o6i-org/crumbs-cli/releases) for an available build. Once the first release is published, install it with curl.

```sh
curl -fsSL https://github.com/o6i-org/crumbs-cli/releases/latest/download/install.sh | sh
export PATH="$HOME/.local/bin:$PATH"
crumbs --version
```

The installer checks the archive against the release's SHA-256 checksum and places the executable in `~/.local/bin`. You can also download an archive and `checksums.txt` from the release page.

## Connect

```sh
crumbs login
crumbs auth status
crumbs inbox --json
```

Choose one workspace in your browser. Start with read-only access. Workspace owners and admins can connect directly. Other members need **Members may connect their own AI** enabled in Crumbs PA settings.

With write access, resolving and reopening tasks takes effect immediately. Customer messages, staff handoffs and review decisions require your approval in Crumbs.

Run `crumbs logout` to disconnect. Never share a sign-in code, token or private workspace data in an issue.
