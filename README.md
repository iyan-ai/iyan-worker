# iYan Worker

iYan Worker lets the iYan server run file and shell tools on a machine of
yours, inside the folders you allow, for your own account only. It is the
"remote hands" of an iYan chat: the model, the quota and every iYan tool stay on
the server, and the worker only reads and writes the folders you shared and runs
the commands you permitted. It is one static binary that only connects out (one
WebSocket over TLS), never listens on a port, and writes every call to a local
audit log.

This repository holds the release downloads and the documentation. Published by
PontSys Inc.

## Requirements

- An iYan **Max** or **Enterprise** account (the worker key is created in
  iYan, Settings > Workers).
- Linux (x86_64 or arm64), macOS (Apple silicon or Intel), or Windows
  (x64, experimental).

## Install

Pick your system, install the binary, then follow [Enrol and install the
service](#enrol-and-install-the-service).

## Linux and macOS: install script

```sh
curl -fsSL https://github.com/iyan-ai/iyan-worker/releases/latest/download/install.sh | sh
```

The script downloads the archive for your system and `SHA256SUMS`, checks the
checksum (it stops when it cannot or when it differs), and copies the binary to
`/usr/local/bin` as a root-owned file (it uses `sudo` for that copy only; with
no `sudo` it installs a file owned by you and says so). The folder itself is
root-owned on Linux and on a stock macOS, but Homebrew on an Intel Mac makes
`/usr/local/bin` user-owned: then the binary is only as protected as that
folder. Set `IYAN_WORKER_INSTALL_DIR` to install into a folder of your own
instead. The script only accepts an `https://` download address (plain `http://`
only for a local test server). It never runs the binary.
To read it first:

```sh
curl -fsSLO https://github.com/iyan-ai/iyan-worker/releases/latest/download/install.sh
less install.sh
sh install.sh
```

`IYAN_WORKER_VERSION=v0.1.0` installs a given release instead of the latest.

### Debian and Ubuntu (.deb), Fedora, RHEL and Rocky (.rpm)

```sh
# Debian, Ubuntu (use arm64 on ARM)
curl -fsSLO https://github.com/iyan-ai/iyan-worker/releases/latest/download/iyan-worker_amd64.deb
sudo dpkg -i iyan-worker_amd64.deb

# Fedora, RHEL, Rocky (use aarch64 on ARM)
curl -fsSLO https://github.com/iyan-ai/iyan-worker/releases/latest/download/iyan-worker_x86_64.rpm
sudo dnf install ./iyan-worker_x86_64.rpm
```

The packages are not signed with a package key yet (check them against
`SHA256SUMS`, below). `dnf install` of a local file accepts that; with plain
`rpm` (SUSE, or recent Fedora) add `--nosignature`:
`sudo rpm -i --nosignature iyan-worker_x86_64.rpm`.

The package only installs `/usr/bin/iyan-worker` and the documentation in
`/usr/share/doc/iyan-worker/`. It does not enrol the machine, create a user or
start a service: that depends on your choices, see below.

### macOS

The macOS archive holds one universal binary (Apple silicon and Intel). It is
**ad-hoc signed, not notarised** by Apple. In practice:

- Installing with the script above, or with `curl` and `tar` as below, works
  directly: files fetched by `curl` carry no quarantine mark.
- A file downloaded **with a browser** is quarantined and Gatekeeper refuses to
  open it ("cannot be verified"). Remove the mark once with
  `xattr -d com.apple.quarantine iyan-worker` after extracting it.

```sh
curl -fsSLO https://github.com/iyan-ai/iyan-worker/releases/latest/download/iyan-worker_darwin_universal.tar.gz
tar -xzf iyan-worker_darwin_universal.tar.gz iyan-worker
sudo install -o root -g wheel -m 0755 iyan-worker /usr/local/bin/iyan-worker
```

Put the binary in a root-owned folder such as `/usr/local/bin`: `install`
warns when it is not.

### Windows (experimental)

Download `iyan-worker_windows_amd64.zip` from the
[latest release](https://github.com/iyan-ai/iyan-worker/releases/latest), then
in PowerShell, in the folder of the download:

```powershell
# Compare with the line for this file in SHA256SUMS (download it from the same release)
Get-FileHash .\iyan-worker_windows_amd64.zip -Algorithm SHA256
Expand-Archive .\iyan-worker_windows_amd64.zip -DestinationPath "$env:ProgramFiles\iyan-worker"
```

Add `C:\Program Files\iyan-worker` to the system `PATH` (or call the exe by its
full path). The program is not code-signed yet, so Windows SmartScreen may warn
on first run of a downloaded file.

### Verify the download

Every release has a `SHA256SUMS` file listing each artefact:

```sh
# Linux
sha256sum -c --ignore-missing SHA256SUMS
# macOS
shasum -a 256 -c --ignore-missing SHA256SUMS
```

On Windows compare the `Get-FileHash` output with the line of `SHA256SUMS`.
`iyan-worker version` prints the version and the commit it was built from.

## Enrol and install the service

Get the worker key first: in iYan, Settings > Workers, create a worker key (valid
one hour, usable once, good for nothing else). `enroll` asks for it on the
terminal (hidden); in a script give `--key-file path`, or set `IYAN_WORKER_KEY`.
Enterprise servers: replace `https://app.iyan.ai` with your server's address.

<!-- seq:linux-system -->
**Linux, as a system service** (dedicated user, hardened unit, sandbox required):

```sh
sudo iyan-worker enroll --system --server https://app.iyan.ai --name build-server --root project-a=/srv/project-a --exec allowlist
sudo iyan-worker install
```

<!-- seq:linux-user -->
**Linux, for your own user** (a systemd user service):

```sh
iyan-worker enroll --server https://app.iyan.ai --name build-server --root project-a=$HOME/project-a --exec allowlist
iyan-worker install --user
```

To keep it running when you are logged out: `loginctl enable-linger $USER`.

<!-- seq:macos -->
**macOS** (a launchd agent of your user, no sudo):

```sh
iyan-worker enroll --server https://app.iyan.ai --name build-server --root project-a=$HOME/project-a --exec allowlist
iyan-worker install
```

<!-- seq:foreground -->
**In the foreground**, to try it (any system):

```sh
iyan-worker enroll --server https://app.iyan.ai --name build-server --root project-a=$HOME/project-a --exec allowlist
iyan-worker run
```

<!-- seq:windows -->
**Windows (experimental)**: only `--exec off` or `shell`; no sandbox; from an
administrator prompt, with a limited account (never LocalSystem):

```sh
iyan-worker enroll --server https://app.iyan.ai --name build-server --root project-a=C:\Work\project-a --exec shell
iyan-worker install --account .\iyan-worker
```

`--exec` is `off` (default: no command tool), `allowlist` (only commands on the
allow list) or `shell` (any command in a root). Every setting is in
[docs/configuration.md](docs/configuration.md). `iyan-worker status` shows the
sandbox you really have.

## Security

Read [docs/security.md](docs/security.md) before you enable commands. The allow
list is a guard rail, not a sandbox: `make`, `npm`, `go` and a repository's git
hooks run code. What the platforms offer today:

- **Linux system service**: the supported hardened deployment (Landlock
  sandbox, systemd unit, dedicated user).
- **macOS and Linux per-user installs: best effort.** The sandbox stops direct
  access to the worker's key, configuration and audit log and direct writes
  outside the folders you share, and the escapes tested are closed, but these
  installs run as you in your login session. Use them on a developer machine
  you trust, not as a boundary against a determined attacker.
- **Windows: experimental, no sandbox.** Only `off` and `shell`, as a limited
  account you name.

On every platform commands can still read the rest of the machine and use the
network. The worker holds no model key; its identity is an Ed25519 key that
never leaves the machine, and every call is checked against a local policy the
server cannot widen. To report a vulnerability see [SECURITY.md](SECURITY.md).

## Help

Questions and support: support@iyan.ai

© PontSys Inc. All rights reserved.
