# Configuration reference

The configuration is one YAML file written by `iyan-worker enroll` and edited
with `roots` and `allow` (or by hand). Unknown keys are an error. The file is
created with mode 0600 in a 0700 folder; editing keeps the mode and the owner
it has (a Linux system install makes it `root:iyan-worker`, mode 0640, so the
service can read it but not change its own policy). The daemon reads the file
once at start: restart it after a change.

The private key is in a separate file (`worker.key`, in the state folder). The
API key used at enrolment is never stored.

```yaml
server: https://app.iyan.ai        # required, https (or http for localhost)
worker_id: abc123                  # given by the server at enrolment
name: build-server
insecure_http: false               # true only if enrolled with --insecure-http
state_dir: /var/lib/iyan-worker    # written by enrol, always absolute: key, audit log, state file

roots:                             # the shared folders
  - name: project-a                # 1-64 chars: letters, digits . _ -
    path: /srv/project-a           # absolute
  - name: infra
    path: /srv/infra

exec:
  mode: allowlist                  # off (default) | allowlist | shell
  sandbox: required                # auto (default) | required | off
  home: /var/lib/iyan-worker-home  # written by enrol: private HOME of commands
  read_paths:                      # extra read-only folders for commands (toolchains)
    - /usr/local/go
    - /home/build/.nvm
  allow:                           # allowlist mode only
    - ls
    - git
    - go
    - /opt/tools/deploy            # a path: absolute, outside the roots and the home
  env_pass: [GOPATH, HTTPS_PROXY]  # names of daemon variables commands may see
  env_assign: [MY_FLAG]            # more names a command line may set (allowlist)
  timeout_default_s: 120           # default command timeout
  timeout_max_s: 1800              # hard ceiling, whatever the call asks (max 1800)

tls:
  ca_file: /etc/ssl/my-ca.pem      # optional private CA, added to the system roots
```

## Keys

| Key | Meaning |
| --- | --- |
| `server` | Base URL of the iYan server. `https` always; `http` only for `localhost`, `127.0.0.1`, `::1`, unless `insecure_http` is set. No credentials, query or fragment. The tunnel is `<server>/kira/worker/connect` over `wss`. |
| `worker_id`, `name` | Returned by the server at enrolment. The id goes into the signed authentication string and must match `[A-Za-z0-9._-]{1,128}`. |
| `insecure_http` | Set by `enroll --insecure-http` for a non-loopback `http` server. Traffic, including the commands and file contents, is then readable on the network. |
| `state_dir` | Where `worker.key`, `audit.log` and `state.json` live. `enroll` always writes the absolute path (the system state folder, the user's state folder, or the folder of `--config`), so a service that starts with only `run --config <file>` finds the key where enrolment put it. A configuration without it falls back to the layout of the config path. Commands can never read this folder (sandbox). |
| `roots` | Named folders. The server only ever sees the names. Every file tool works through `os.Root`: `..` and symbolic links cannot leave a root. A root may not contain, or lie inside, the state folder, the command home or the configuration file (enrol, `roots add` and `run` refuse it). |
| `exec.mode` | `off` (default): no command tool is offered and calls are refused. `allowlist`: each command that runs must be in `allow` (run by the checking interpreter, not by `/bin/sh`). `shell`: any command, in a root. Windows: only `off` and `shell`. |
| `exec.sandbox` | `auto` (default): confine commands when the platform offers it (Linux Landlock, macOS `sandbox-exec`), otherwise run them unsandboxed and say so in `status` and in the log. `required`: refuse every command when no sandbox can be applied (the Linux system install writes this). `off`: never, by explicit local choice. See [security.md](security.md). |
| `exec.home` | The private `HOME` of commands, with a `tmp` folder inside. Written by enrol: `<state_dir>-home` (`/var/lib/iyan-worker-home` on a system install). Never the state folder. Commands may write here, so keep it on the filesystem you want build caches on. |
| `exec.read_paths` | Absolute folders (or files) commands may read and run programs from, in addition to the system folders: `/usr/local/go`, `/home/build/.nvm`, `/opt/toolchain`. If the folder has a `bin`, it is added to the commands' `PATH`. They are read-only and must not contain the state folder. |
| `exec.allow` | Command names. A bare name matches that command only, resolved against a fixed `PATH` of absolute folders outside the roots and the command home. An entry that is a path must be **absolute and outside the roots and the command home**: a program the model can write must not be allowed by its path (config load and `allow add` refuse it). `eval`, `exec`, `source`, `.`, `cd`, `trap`, `command`, `builtin`, `alias`, `hash` and every builtin but `echo printf test [ true false pwd` are refused even when listed. Written at enrolment in allowlist mode with the default list (below). |
| `exec.env_assign` | Variable names a command line may set in front of a command, on top of `GOOS GOARCH GOFLAGS CGO_ENABLED NODE_ENV CI DEBUG FORCE_COLOR NO_COLOR TZ LC_ALL LANG`. `PATH`, `IFS`, `HOME`, `SHELL`, `ENV`, `BASH_ENV`, `LD_*` and `DYLD_*` cannot be added. |
| `exec.env_pass` | Variables copied from the daemon's environment into commands, in addition to `PATH`, `HOME` (the command home), `TMPDIR`, `LANG`, `TERM`, `NO_COLOR` and `GIT_TERMINAL_PROMPT`. Everything else is hidden from commands. |
| `exec.timeout_default_s` | Timeout when the call gives none. |
| `exec.timeout_max_s` | The longest a command may run. The server's `timeout_s` and the call's `timeout_seconds` are clamped to it; at most 1800 (30 minutes). |
| `tls.ca_file` | PEM bundle appended to the system roots, for a server whose certificate comes from a private CA. There is no option to skip verification. TLS 1.2 is the minimum. |

## Default allow list

`ls cat head tail grep rg find wc sort uniq diff echo pwd mkdir cp mv touch
true false test [ printf git go gofmt node npm pnpm yarn npx python python3 pip
pip3 pytest make cargo rustc dotnet mvn gradle java javac`

Left out on purpose: `curl wget ssh scp nc` (network), `sudo su` (privilege),
`rm` (deletion goes through `workspace_delete`; add `rm` yourself if you want
it), `docker`, `sh bash env xargs sed awk` (they run other commands).
`find -exec`, `-fprint*`, `-delete`, `git -c`, `git -C` outside the working root, `git rebase -x`, `git submodule foreach`, `git bisect run`, `git filter-branch`, `--output` and `git config` writes of keys that name a program are refused on the final argument list. This reduces accidents; it is not a boundary (`make`, `npm`, `go`, `python`, a repository's own git aliases and hooks still run code, which is what the sandbox is for).

## Limits

| What | Limit |
| --- | --- |
| Frame from the server | 512 KiB (8 KiB before authentication) |
| Result content | 256 KiB |
| File read output | 256 KiB, 2000 lines per call, lines cut at 4000 characters |
| File write or edit | 5 MiB |
| Command output | 60 KB, head and tail kept, the cut size is reported |
| Search | 200 hits, files up to 1 MiB, 50000 files |
| Listing | 600 entries, depth 4 |
| Concurrent calls | 4 (`busy` above) |
| Audit log | 10 MB per file, 3 files, arguments cut to 2000 characters |

## Environment variables

| Variable | Use |
| --- | --- |
| `IYAN_WORKER_KEY` | The API key for `enroll` (after `--key-file` and `--key`). |

## Files

| File | Mode | Content |
| --- | --- | --- |
| `config.yaml` | 0600 (`root:iyan-worker` 0640 on a system install: the service reads it and cannot change it) | this file |
| `worker.key` | 0600, `run` refuses anything more open | base64 seed of the Ed25519 key |
| `audit.log`, `audit.log.1`, `audit.log.2` | 0600 | JSON lines: `time`, `call_id`, `tool`, `args`, `duration_ms`, `ok`, `error`, or an `event` (changing calls also write an `event: begin` line before they run) |
| `state.json` | 0600 | pid and connection state, for `status` |
| command home (`exec.home`) | 0700 | caches and scratch files of commands |
