# Security model of iyan-worker

`iyan-worker` runs on your machine and does what a remote server tells it to
do, inside limits you set. This page says what it protects, against whom, on
which platform, and where its guarantees stop. PontSys Inc. publishes iYan and
this program.

## Support levels

Read this first. What the worker can promise depends on the platform:

- **Linux, system service (`sudo iyan-worker install`): the supported hardened
  deployment.** Dedicated user, hardened systemd unit, Landlock sandbox
  required, configuration the service cannot change.
- **macOS, and Linux per-user installs: best effort.** The sandbox stops direct
  file access to the worker's key, configuration and audit log and direct
  writes outside the roots, and every escape listed below as tested is closed.
  But these installs run as you, inside your login session: macOS offers many
  system services to every process of an account, Apple has deprecated
  `sandbox-exec`, and a Linux per-user install can be reached through your
  session on kernels older than Landlock ABI 9 (`systemd-run --user`). Use them
  on a developer machine you trust, as protection against accidents and
  against a model that has been talked into something, **not as a boundary
  against a determined attacker**.
- **Windows: experimental, no sandbox.** Commands run as the service account
  and can read the key.

## The short version

- The server is **not trusted**. Everything it sends is bounded, checked
  against a local policy, and written to a local audit log. The server can
  never widen what the local configuration allows.
- A model that reads a hostile file can be talked into asking for anything. The
  worker treats the model as untrusted too.
- The worker **only connects out**. It opens no port, no local HTTP, no
  profiler, no metrics endpoint.
- **File tools** (`workspace_read`, `write`, `edit`, `delete`, `move`, `list`,
  `search`) cannot leave the roots: they work through `os.Root`.
- **Commands** (`workspace_exec`) are the dangerous part, because a program can
  do anything its user can. The boundary for them is **the operating system**,
  not a list of command names, and how strong it is depends on the platform
  (see "Support levels" above):
  - on **Linux** every command runs under Landlock (and `no_new_privs`): it
    can read and write only the roots, a private command home and a private
    temporary folder, and read (and run programs from) the system folders. It
    cannot read the worker's private key, its configuration or its audit log,
    cannot erase or rewrite them, and cannot write anywhere else. On kernels
    with Landlock ABI 6 and newer it also cannot signal processes outside the
    sandbox or connect to their abstract Unix sockets, and from ABI 9 it cannot
    connect to their pathname sockets (session bus, systemd user manager, SSH
    agent, Docker socket). As a system service that is a real boundary; in a
    per-user install on an older kernel it is not (see "Linux" below);
  - on **macOS** the file rules are applied with `sandbox-exec`, which Apple
    deprecated but still ships, and the profile denies the system services a
    command could use to act outside the sandbox: Mach lookups are denied by
    default with a short allow list, plus Apple events, preference writes,
    mounts, signals and Unix sockets outside the sandbox. This is best effort:
    see "macOS" below for what was tested and what stays open;
  - on **Windows** there is **no sandbox** in this version, and Windows is
    experimental.
- **The allow list is a guard rail, not a sandbox.** An allow list of developer
  tools can never stop code execution: `go run`, `make`, `npm` scripts, `python
  -c`, `git` hooks and aliases run code by design. In `allowlist` mode the
  worker at least runs exactly what it checked (see below), but what a listed
  program does is up to the program.
- The worker binary itself must not be writable through the roots (see "The
  worker binary" below): the worker refuses to start, install or enrol when it
  lies inside a root, the command home or its temporary folder, and, in a
  system install, when the service user could replace it. In a per-user install
  the binary is yours and the check only warns.
- Commands are **off by default** (`exec.mode: off`). Use `off` when you only
  need files.

## Control by platform

"yes" is a property the code and its tests establish on that platform; "best
effort (see limits)" means the control exists and the listed escapes are closed
but the platform offers other ways around it, described in the section of that
platform; "no" means there is none.

| Control | Linux system service | Linux per-user | macOS | Windows |
| --- | --- | --- | --- | --- |
| File tools stay in the roots (`os.Root`) | yes | yes | yes | yes |
| Local policy the server cannot widen | yes | yes | yes | yes |
| Local audit log, fails closed | yes | yes | yes | yes |
| Audit line written before every changing call | yes | yes | yes | yes |
| Commands cannot read the key, the configuration, the audit log through the file system | yes (Landlock) | best effort: yes through the file system; on kernels below ABI 9 a command can ask your user manager (`systemd-run --user`) to read them outside Landlock | best effort: yes through the file system (sandbox-exec); see "macOS" for the system services that stay open | no |
| Commands cannot write outside roots, command home, temp folder | yes (Landlock) | best effort (same caveat as the row above) | best effort: direct writes yes; mounts, preference writes and the named services are closed, only the allow-listed services stay reachable | no |
| Commands cannot signal, or reach the sockets of, processes outside the sandbox | yes on ABI 6+ (signals, abstract sockets) and ABI 9+ (pathname sockets); `status` says which | best effort: as the system service on ABI 9+; below, no, and `status` prints `user session reachable` | best effort: signals and Unix sockets outside the sandbox are refused; TCP to local services and the Mach services of the allow list are open | no |
| Commands cannot read the rest of the machine | no (whatever the user can read) | no | no | no |
| Commands cannot use the network | no (open: builds need it) | no | no | no |
| Commands cannot exhaust the disk, CPU or memory | no | no | no | no |
| `allowlist` mode (interpreter that runs what it checked) | yes | yes | yes | **refused** |
| `shell` mode | yes, inside the sandbox | yes, inside the sandbox (best effort) | yes, inside the sandbox (best effort) | yes, no sandbox |
| Process group killed on timeout and cancel | yes | yes | yes | process tree (`taskkill /T`) |
| Dedicated system user and hardened unit | yes (`install`) | no (runs as you) | no (per-user agent) | no (service account you choose) |
| Refuses to run as root / administrator | yes (root) | yes (root) | yes (root) | yes (LocalSystem, elevated token) |
| Daemon memory not readable by its own commands | yes (non-dumpable) | yes (non-dumpable) | best effort: `PT_DENY_ATTACH` refuses debuggers and the profile denies task ports; not a defence against root | no |
| Worker binary location checked at `run`, `install`, `enroll`, `roots add` | yes: outside the roots, and not writable by the service user | best effort: outside the roots; a binary you own only warns | best effort: outside the roots; a binary you own only warns, install in a root-owned folder | partly (location checked, ACLs not) |

"Sandbox" means `exec.sandbox` is `auto` or `required` and the kernel offers it.
`iyan-worker status` prints what you really have:

```
sandbox:  landlock (ABI 11) (exec.sandbox: required)
sandbox:  landlock (ABI 8, pathname sockets open) (exec.sandbox: required)
sandbox:  landlock (ABI 5, signals and abstract sockets not scoped, pathname sockets open, user session reachable) (exec.sandbox: auto)
sandbox:  sandbox-exec (best effort) (exec.sandbox: auto)
sandbox:  none (Landlock is not enabled in this kernel) (exec.sandbox: auto: commands run UNSANDBOXED)
```

## The sandbox

### What it is

For every command the daemon starts itself again as a hidden helper
(`iyan-worker __exec`; the request travels on an inherited file descriptor,
never on the command line). The helper confines itself first and only then runs
the command, so the command never has a moment without the restrictions. In
`shell` mode the helper becomes `/bin/sh -c`; in `allowlist` mode it runs the
interpreter (below). Timeouts, `cancel` and the 60 KB output cut work through
the helper; the helper and everything the command starts are in one process
group, which is killed as a whole.

### Linux

`PR_SET_NO_NEW_PRIVS` and Landlock (go-landlock, best-effort ABI negotiation:
the strongest ABI the kernel has, up to ABI 11). The filesystem rights are
always handled; the kernel adds, when it has them, the IPC scopes (ABI 6: no
signals to, and no abstract Unix sockets of, processes outside the sandbox) and
the right to connect to pathname Unix sockets (ABI 9; nothing is granted it
except the resolver and name service cache sockets under `/run/systemd/resolve`,
`/run/nscd` and `/run/resolvconf`). Allowed:

| Where | Access |
| --- | --- |
| the roots, the command home, its `tmp` folder | read, write, run programs |
| `/usr /bin /sbin /lib* /etc /opt /nix /snap /proc /sys`, and `/run/systemd/resolve` `/run/resolvconf` `/run/NetworkManager` (for DNS) | read, run programs |
| `exec.read_paths` (toolchains installed elsewhere: `/usr/local/go`, `~/.nvm`...) | read, run programs |
| `/dev/null /dev/zero /dev/full /dev/tty` | read, write |
| `/dev/random /dev/urandom` | read |
| everything else, **including the state folder and the configuration file** | **nothing** |

Landlock cannot subtract from a folder it allows as a whole, so `/etc` and any
read path that contains the configuration file or the state folder is allowed
entry by entry, leaving those out. Network access is **not** restricted (builds
need it); no TCP or UDP rule is used even when the kernel supports them.

Processes the command starts itself are inside the sandbox, so a command can
still signal them and use their sockets (a dev server, a build daemon it
started). What it cannot do, on a kernel with the ABI, is talk to a program
that was already running outside: `systemd-run --user`, the session bus, a
running Docker daemon, an SSH agent.

Limits on Linux, honestly:

- **Landlock must be available.** It needs kernel 5.13 or newer with Landlock
  in the active security modules (`cat /sys/kernel/security/lsm`). If it is
  not, `exec.sandbox: auto` runs commands **unsandboxed** (and says so in
  `status` and in the log at start) and `required` refuses every command. The
  system install writes `required`.
- On kernels with Landlock ABI 1 (5.13), moving or linking a file between two
  different folders fails (`EXDEV`): `mv a/x b/x` inside a root does not work
  there; ABI 2 (5.19) fixes it.
- Reads outside the roots are still possible wherever the service user can read
  and Landlock allows: the system folders, `/proc` (the environment of other
  processes of the same user), and the read paths. Commands can read `/etc`.
- **Kernels older than ABI 6 (before Linux 6.12)** do not scope signals or
  abstract sockets, and kernels older than ABI 9 do not restrict `connect()` on
  pathname sockets: a command can then reach a systemd user manager, a session
  bus, an SSH agent or the Docker socket, if its user can. In a per-user
  install that means a command can ask `systemd-run --user` to run something
  outside Landlock. `status` prints `signals and abstract sockets not scoped`,
  `pathname sockets open` and, when the account has such a session,
  `user session reachable`. The system install is not affected (its user has no
  session and the unit hides `/run/user`).
- The ABI 6 and ABI 9 rules were exercised on a kernel with ABI 8: the signal
  and abstract socket tests ran and pass; the pathname socket test is skipped
  on kernels below ABI 9 (it needs one), so that rule rests on the kernel's
  documented behaviour until it has been run on such a kernel.
- A program that is already running outside the sandbox and that a command can
  reach through the network (a local web service on `127.0.0.1`) is not
  restricted.
- Anything a command can reach on the network, it can reach.

### macOS

**Best effort.** `/usr/bin/sandbox-exec` with a generated profile. Apple
deprecated `sandbox-exec`: it works on current macOS (tested on macOS 27.2.1,
Apple silicon), but it can change or disappear, and a macOS worker is meant for
a developer machine you trust, not as a boundary against a determined
attacker. The paths of the profile are passed as parameters, never spliced into
the text. `iyan-worker status` and the start of the daemon print
`sandbox: sandbox-exec (best effort)`.

The profile starts from "allow" (a profile that denied everything would break
every tool), then closes, in this order of rules (the last matching rule wins):

- **Files.** Writes are denied except in the roots, the command home and its
  temporary folder, and `/dev/null`, `/dev/zero`, `/dev/dtracehelper` and
  `/dev/fd/N`. No terminal devices: reading or writing `/dev/tty*` and
  `/dev/pty*` is refused (commands have no terminal; this stops keystrokes into
  your terminal). The state folder and the configuration file are neither
  readable nor writable. Mounting is denied (`file-mount`).
- **Mach and XPC services are denied by default** (`(deny mach-lookup)`), with
  an allow list of the eleven services that ordinary tools asked for in testing:
  `system.notification_center`, `system.opendirectoryd.libinfo` and
  `.membership` (user and group names), `logd`, `diagnosticd` (logging),
  `bsd.dirhelper` (cache and temporary folder lookup), `FSEvents` (file
  watchers), `trustd.agent` and `trustd` (certificate trust for https),
  `SystemConfiguration.configd` and `.DNSConfiguration` (proxy and resolver
  settings). Everything else is refused, including DiskArbitration and the disk
  image services (`com.apple.diskimages*`), Launch Services (`launchservicesd`,
  `lsd.*`, `quarantine-resolver`), the Apple event service, the launchd job
  interfaces (`xpc.launchd.*`), the pasteboard, the keychain daemons
  (`SecurityServer`, `securityd`), the authorization daemon (`authd`), the
  window server and every third-party helper. The named ones are denied again
  after the allow list, so adding a service to the list cannot reopen them.
- `appleevent-send`, `user-preference-write` (so `defaults write` cannot change
  another application's preferences, for example its startup command),
  `mach-priv-task-port` (no `task_for_pid`).
- **Signals** only to the command's own processes (`same-sandbox`): a command
  cannot signal your other programs, the helper that started it or the daemon.
  The daemon stops a command from outside, which still works.
- **Unix sockets**: connecting is refused except to the resolver
  (`/var/run/mDNSResponder`), the system log (`/var/run/syslog`) and sockets
  inside the roots, the command home and its temporary folder. The Docker
  socket, the SSH agent and any other socket of your session are refused. TCP
  and UDP are not restricted (builds need the network).
- Running `open`, `osascript`, `launchctl`, `crontab`, `at` and `batch` by
  their system path is refused. This is **extra only**: a copy of a program is
  not caught by a name; the Mach and Apple event denials are the measure.

What was tried from inside the sandbox on macOS 27.2.1 (the sandbox test
suite covers them; every attack was first run outside the
sandbox as a positive control, and the result of the same command under the
profile before and after this fix is given):

| Attempt from inside | Outside the sandbox | Earlier profile (allow default) | Now |
| --- | --- | --- | --- |
| `hdiutil attach -mountpoint <folder outside roots> img.dmg` | mounts | **mounted** (image of the attacker over the folder) | refused |
| `diskutil image attach --mountPoint <folder outside roots> img.dmg` | mounts | **mounted** | refused |
| `defaults write <other domain> k v` | writes | **written** to `~/Library/Preferences` | refused |
| connect to a Unix socket outside the roots (test listener, Docker Desktop socket) | connects | **connected** | refused |
| `ssh-add -l` against `SSH_AUTH_SOCK` | lists | **reached the agent** | refused |
| `kill -TERM` a process of the same user | signals | **signalled** | refused |
| `security find-generic-password -w` on a keychain item whose ACL trusts any application | reads | **read** | refused |
| `pbpaste` (clipboard) | reads | **read** | refused |
| `screencapture` | not run | refused (needs a screen permission) | refused |
| application started through Launch Services (`NSWorkspace`, `open`) that reads the key | starts | refused (since the earlier fix) | refused |
| Apple event to Finder (`NSAppleScript`, `osascript`) | sent | refused | refused |
| `launchctl submit` and `launchctl bootstrap` of a job (name denial lifted to test the IPC alone) | not run | no job started (it failed with an allow-everything profile too, so this row proves little) | no job started |
| `networksetup -setdnsservers NoSuchService` (a service that does not exist, so nothing could change) | refused: not a recognised service | not run | `AuthorizationCreate() failed` (the log shows the `authd` lookup denied) |
| `scutil` set of a `State:` key (network configuration) | refused: `Permission denied` (configd itself refuses, outside the sandbox too) | not run | refused: `Permission denied` (the same refusal as outside, so the profile proves nothing here) |
| `security add-trusted-cert` (certificate trust settings) | not run (would prompt) | not run | fails: the keychain daemon (`SecurityServer`) is denied; the trust settings are unchanged |
| `mount_hfs` on a disk image device you own, over a folder outside the roots | mounts | refused (write denied on the folder) | refused |
| `crontab`, `at`, `sudo`, `ps` | run | cannot run (setuid programs, or denied by name) | cannot run |

Ordinary tools verified inside the profile, all working: `go build` with a
module download into the command home (`github.com/google/uuid`), `git clone
--depth 1 https://github.com/octocat/Hello-World.git`, `git init`, `git
status`, `git commit`, `node -e`, `node` fetch over https, `node` recursive
`fs.watch`, `npm --version`, `npm install is-odd`, `python3 -c`, `python3 -m
venv` and `pip install six`, `urllib` over https, `cc hello.c`, `clang` with
`-framework Foundation`, `curl https://github.com` and `http://www.google.com`,
`java -version`, `deno eval`, `bun -e`, `php -r`, `ruby -e`, `perl -e`,
`dotnet --version`, `cmake --version`, `gh --version`, `rsync --version`, `ssh
-V`, `openssl version`, `sqlite3`, `tar`, `make`, `codesign -s -`, `lipo`,
`xcrun --find`.

What stops working under it, by design or as a side effect: programs that
need a terminal device (`python -c 'import pty; pty.openpty()'`, `script`,
`expect`, `ssh -t`); debuggers (no task ports; `lldb -p`, `sample`, `dlv`
attach); setuid programs (`ps`, `sudo`; they could not run under
`sandbox-exec` before either); anything that talks to a Unix socket outside the
folders (the `docker` client, an SSH agent, iOS device tools); `swiftc`, whose
module cache lives in `/var/folders` (it failed with the earlier profile as
well; `cc` works but prints a warning that it could not create its `xcrun_db`
cache file in `/var/folders`); and anything that needs one more Mach service than the list above (a
tool that does is not worked around: it fails, and the `Sandbox` entries of the
unified log (`log show --predicate 'sender == "Sandbox"'`) name the service).

**What stays open on macOS, by name:**

- **The Mach services of the allow list**, and the kernel interfaces that no
  rule here covers. `FSEvents` shows which files change anywhere; `configd` and
  `trustd` are reachable, and their writes are refused for other reasons than
  the sandbox: a `scutil` set of a `State:` key is refused by configd itself
  (`Permission denied`, also outside the sandbox), and `security
  add-trusted-cert` fails inside the sandbox because the keychain daemon
  (`SecurityServer`) is denied, so the trust settings stay unchanged (only
  `networksetup`, `scutil` and `add-trusted-cert` were tried);
  `notification_center` lets a command post notifications other programs may
  listen to. `logd` and `diagnosticd` are reachable too: a purpose-built client
  could probably read the unified log (unverified; the stock `log stream`
  refuses to run sandboxed). `opendirectoryd` lookups work, so account
  information can be read.
- **Other programs of your account that listen on TCP or UDP on this machine**
  (a local database, a dev server, Docker over TCP): the network is open.
- **Reads of everything the account can read**: `~/.ssh`, browser profiles, the
  keychain files themselves (encrypted; the keychain *daemons* are denied, so
  items cannot be unlocked or read through them; an application that reads
  `*.keychain-db` itself still cannot decrypt it without the password), the
  command lines and environment variables of your other processes
  (`sysctl kern.procargs2` returned the environment of a non-platform process
  of the same user from inside the profile, and no rule found in testing closed
  it), the names of the files that change (`FSEvents`).
- **Permissions you granted to the worker binary** (Full Disk Access, for
  example) are the account's, and a command that is its child may inherit them.
  Do not grant any. This was not tested.
- **`task_for_pid`** is denied by the profile; whether anything else gives a
  command another process's task port when Developer Mode is on is not
  verified.
- **Any stock service not listed in the tests** that the profile does not name
  and the allow list does not carry is denied by default; the list of allowed
  services is therefore the whole set of named services a command can look up.
  Mach access that is not a name lookup (registration, the host port, inherited
  ports) stays under the default allow, and the kernel side of
  `allow default` (IOKit, shared memory, the system calls) is wide open, and
  macOS has no complete inventory of what it exposes.
- **`sandbox-exec` itself**: deprecated and undocumented; a later macOS may
  change what the profile language accepts, and the worker then refuses to run
  commands (`required`) or runs them unsandboxed (`auto`; `status` says).
- **The worker binary.** In a per-user install the binary and its folder belong
  to you. The disk image escape that used to put an attacker's files over that
  folder, and the signals that could kill the daemon so that launchd restarted
  a planted binary, are closed, and the sandbox cannot write there. A binary in
  a user-owned folder is still a weakness for any other way to get a command
  outside the sandbox: put it in a root-owned folder (`sudo install -o root -g
  wheel -m 0755 iyan-worker /usr/local/bin/`). `install` prints a warning
  saying so when it is not.

The daemon asks the kernel to refuse debuggers (`ptrace(PT_DENY_ATTACH)`), so
`lldb -p` from a command cannot read the key from its memory (checked outside
the profile: the attach is refused for a hardened process and works for an
ordinary one). Give the worker a dedicated standard user on a machine that
matters.

### Windows

No sandbox. `shell` mode runs `cmd.exe` as the worker's account. Windows is
**experimental** in this version. See "Windows" below.

### The command home

Commands get `HOME` = a private folder that is **never** the state folder:
`<state folder>-home` by default (on a system install `/var/lib/iyan-worker-home`),
or `exec.home`. Their `TMPDIR` is its `tmp` subfolder. Caches (`~/.cache/go-build`,
`~/.npm`, `~/go`) go there and survive between commands. It is owned by the
service user. The environment commands get is clean: `PATH`, `HOME`, `TMPDIR`,
`LANG`, `TERM`, `NO_COLOR`, `GIT_TERMINAL_PROMPT` and the names in
`exec.env_pass`, never the daemon's variables. `PATH` is the daemon's, reduced
to absolute folders that exist, replaced by their real location (a link into a
root, or `/tmp` for `/private/tmp`, is judged by where it really is) and kept
only if they lie outside the roots and the command home, plus the `bin` folder
of every `exec.read_paths` entry that has one.

## Exec modes

### `off` (default)

The tool is not offered and calls are refused.

### `allowlist`

The line is parsed with a real shell parser (`mvdan.cc/sh`, bash grammar) and
checked: every command that would run must be in the list, and substitution,
`eval`, functions, background jobs, arithmetic, `[[ ]]`... are refused. **Then
the same library's interpreter runs the line, not `/bin/sh`**, inside the
sandbox helper, and decides again for every command it actually starts, after
expansion and quote removal:

- the name must be in the allow list; it is resolved against the fixed `PATH`
  to an absolute path; a program that lies in a root or in the command home is
  refused (and the configuration refuses to list such a path);
- argument guards apply to the final argv: `find` refuses `-exec -execdir -ok
  -okdir -fprint* -fls -delete`; `git` refuses `-c`, `--config-env`,
  `--exec-path`, `-C` outside the working root, `--git-dir`, `--work-tree`,
  `--namespace`, `--upload-pack`, `--receive-pack`, `-O`/`--open-files-in-pager`,
  `-p`/`--paginate`, `difftool`, `mergetool`, `--ext-diff` and the git options
listed below; git also gets
  `GIT_CONFIG_NOSYSTEM=1`, `GIT_CONFIG_GLOBAL=/dev/null`, `GIT_PAGER=cat`,
  `PAGER=cat`, `GIT_TERMINAL_PROMPT=0` and no other `GIT_*` variable but the
  author and committer identity;
- redirections open only files inside the roots (through `os.Root`: symbolic
  links cannot lead out) and `/dev/null`;
- builtins other than `echo printf test [ true false pwd` are refused (`eval
  exec source . command builtin trap alias enable hash cd pushd popd read
  export set kill wait umask...`), and so are `printf -v` and `test -v`/`-R`;
- assignments (`NAME=value cmd`) are allowed only for `GOOS GOARCH GOFLAGS
  CGO_ENABLED NODE_ENV CI DEBUG FORCE_COLOR NO_COLOR TZ LC_ALL LANG` and the
  names in `exec.env_assign`, and a program only receives the daemon's
  variables, never what the line exported.

**What this does not do.** The argument guards reduce accidents; they are not a
boundary. They also refuse, as hardening only, `git rebase -x/--exec`, `git
submodule foreach`, `git bisect run`, `git filter-branch`, `--output`, and `git
config` writes of keys that name a program (`alias.*`, `core.pager`,
`core.editor`, `core.sshCommand`, `core.fsmonitor`, `core.hooksPath`, `*.cmd`,
`diff.external`, `credential.helper`, `gpg.program`, `sequence.editor`,
`pager.*`, `filter.*`...). None of that stops git from running a program: an
alias already in the repository's `.git/config`, a hook, or a spelling nobody
thought of is enough.
A repository's own `.git/config` can define an alias (`!command`) and a core
setting that runs a program; its hooks run on commit and checkout; `go run`
and `go test`, `make`, `npm run` and install scripts, `pytest`, `python`,
`node`, `cargo` build scripts, `mvn`, `gradle` and every other listed build tool
run whatever the repository says, and `GOFLAGS=-toolexec=...` (an allowed
assignment) names a program for `go` to run. The model can write those repositories'
files through the file tools. **This is why the sandbox exists:** it keeps what
runs from reading the key or the audit log and from writing outside the roots.
Without a sandbox (Windows, a kernel without Landlock with `exec.sandbox:
auto`, or `exec.sandbox: off`) the allow list gives you much less than it
looks like.

### `shell`

Any command line, `/bin/sh -c`, in a working folder inside a root, inside the
sandbox where there is one.

Both modes run in their own process group with the clean environment, a
timeout (default 120 s, at most 30 minutes, never more than the local setting),
and the whole group is killed on timeout, on `cancel` and when the worker
stops. Output is cut at 60 KB (head and tail kept). A program that leaves its
process group (`setsid`, a daemon) is **not** killed: it stays inside the
sandbox, but it keeps running.

## Assets and who can reach them

| Asset | Where | Who can read it |
| --- | --- | --- |
| Worker private key | `worker.key`, mode 0600, in the state folder | the worker's user (and root); not the commands where the sandbox is a boundary (Linux system service), and not directly through files in the best-effort installs (macOS, Linux per-user: see "Support levels"); the commands of a Windows worker can |
| The shared folders | the roots | the worker's user; the server through the tools; commands |
| Configuration (policy) | `config.yaml` | on a Linux system install: root writes, the service reads; not the commands. Elsewhere it is protected from commands by the best-effort sandbox only |
| Audit log | `audit.log*`, state folder | the worker's user; not the commands on a Linux system service; on the best-effort installs not directly through files; the commands of a Windows worker can |
| Command home | `<state>-home` | commands, the worker's user |
| Enrolment API key | one request, in memory | never stored, never logged |

## Threats

### 1. A hostile or compromised server

What it can do: send any call, any number of them, any frame.

| Control | What it does | Limit |
| --- | --- | --- |
| Local policy | roots, exec mode, allow list, timeouts, sandbox are read from the local file at start. A call cannot change them. | The server can still do everything the policy allows. Choose it for that. |
| Bounded input | frames are limited to 512 KiB (8 KiB before authentication), text only; a malformed frame or a binary frame closes the connection; unknown frame types are ignored; at most 4 calls run at once (`busy` above); result sizes are capped. | A server can still make the worker busy: it is a denial of service the owner can end by revoking the worker. |
| Challenge / response | the worker signs `"iyan-worker-auth-v1\n" + worker_id + "\n" + nonce + "\n" + host` with its Ed25519 key. It first checks the nonce is exactly the canonical base64 of 32 bytes and the worker id has no separator characters, and it never signs any other data (no signing oracle). The host is the host[:port] it dialled, so a rogue server cannot relay the signature to the real one. | The signature proves the key, not that the server is the real one: that is the job of TLS. |
| TLS | `wss`/`https` only (plain `http` for loopback, or the explicit `--insecure-http` at enrolment). System roots plus an optional private CA. TLS 1.2 minimum. No option skips verification. Redirects are never followed. | A CA that the machine trusts can issue a certificate for the server: pin a private CA with `tls.ca_file` if that matters. |
| Text from the server | names, error bodies and close reasons are stripped of control and format characters before they are printed, logged or stored (no terminal escape injection). | |
| No listening socket | nothing to scan or connect to. | |
| No self-update | a compromised server cannot push code to the worker. | You update by installing a new binary yourself. |

### 2. A stolen worker key

The key lets someone connect as that worker and receive the owner's calls (it
does not let them read anything on your machine by itself: the calls come from
the server). It does let an attacker with that key and a way to get calls
routed to them answer with forged results. Mitigations: the file is 0600 and
`run` refuses a more open one; commands cannot read it through the file
system where there is a sandbox (a boundary on a Linux system service, best
effort on macOS and in a Linux per-user install, see "Support levels"); the
daemon is non-dumpable on Linux and refuses debuggers on macOS, so a command
cannot read its memory through `/proc` or `ptrace`/`lldb` (on macOS best effort:
the environment of a process is readable through `sysctl`, but the daemon's
environment holds no secret); the key only works against the server that enrolled it; **delete the
worker in iYan settings** (the tunnel is closed with 4403 and the public key
forgotten) and run `iyan-worker unenroll` and `enroll` again.

Without a sandbox (Windows, or `exec.sandbox: off`, or no Landlock with `auto`)
any command can `cat` the key. Treat a machine like that as holding a key that
whoever drives the model can take.

The enrolment API key is single-use, scope `worker`, valid one hour, and is
deleted by the server on success.

### 3. Prompt injection through file contents

A file the model reads, a web page it fetched earlier, an issue title: any of
them can contain text that tells the model to read `~/.ssh` or to run a
command. The worker cannot tell an instruction of the user from an instruction
planted in a file. What limits the damage:

- the roots: the file tools cannot read or write outside them, even through
  symbolic links or `..`; absolute paths are refused; special files are
  refused; a root may not contain or lie inside the state folder, the command
  home or the configuration file;
- the sandbox, for commands: no direct access to the key, the configuration
  or the audit log and no direct writes outside the roots, home and temp. On a
  Linux system service this is a boundary; on macOS and in a Linux per-user
  install it is best effort (system services of the account stay reachable, see
  "macOS" and "Linux" for what was tested and what is open); on Windows there is
  none;
- the dedicated user: it should own nothing and have access to nothing but the
  roots (no SSH keys, no cloud credentials, no browser profile). **A command
  can still read everything this user can read**, and use the network, so do not
  give that account secrets;
- the clean environment;
- the user approval in iYan: with `auto_approve` off, the chat asks you before
  it runs a command or deletes something. Keep it off for machines that matter;
- the audit log, to see afterwards what was asked.

### 4. Other users and processes on the machine

The key and the configuration are 0600 (or `root:iyan-worker` 0640); the state
folder is 0700. On a Linux system install the unit runs as a user that has no
login and owns only its state folder and its command home. Anyone who is root
on the machine, or who runs as the worker's user outside the sandbox, can do
anything the worker can: this program does not defend against them.

### 5. Denial of service by a command

A command can fill the disk (in the roots and in the command home), use all the
CPU or the memory, and fork. The unit sets `TasksMax=512`; nothing else limits
a command. Put the roots and the command home on a **separate filesystem or a
quota**, and add `MemoryMax=` and `CPUQuota=` to the unit if you need them.

## Secrets of a command

A command may need a value only you have. iYan shows you the machine, the whole
command and the folder, and asks for the value in a private card; agreeing is
also the approval of that command, and it is asked every time, `auto_approve`
or not.

What happens to the value:

- **It goes through the iYan server.** This is the difference with the desktop
  app running on your own computer, where the value never leaves it. The server
  keeps it in memory only (sealed until it is sent to the worker), never in its
  database, logs, traces or history, and the model is never given it.
- It reaches the worker in its own field of the call, over the same TLS tunnel
  as everything else, and is put in the environment of that one command. It is
  not on a command line, not in a file, not in the audit log (which names the
  variable), the daemon log or the state file.
- What the command prints is masked before it leaves the machine, and so is
  what later calls read, for 15 minutes (a file the command wrote it to). The
  worker keeps the value in memory for that time, for masking only.

What it does **not** protect against:

- **The command you agree to has the value and can do anything with it**: send
  it over the network, write it to a file, encode it in a way the masking does
  not know (reversed, split, compressed, encrypted). Read the command on the
  card. A script of a shared folder that the command runs may have been written
  by the model, and the card does not show what is in it.
- A file the value was written to stays on the machine. After 15 minutes, or a
  restart of the worker, reading it is no longer masked.
- Other processes of the same account can read the environment of a running
  process (on Linux with the Landlock sandbox another command of the worker
  cannot; elsewhere it may). A process the command detached from its process
  group keeps the value for as long as it lives.
- A program given the value as an argument (`curl -H "Authorization: Bearer
  $TOKEN"`) shows it to everyone who can list processes.
- Short values are masked as they are, which can hide ordinary words; and a
  value can be guessed back from what a search matches in a file that holds it.
- A server taken over could send commands with or without values as it pleases
  (see threat 1): it sees every value you type into it.

No administrator password is ever asked for a worker.

## File tools (`os.Root`)

Protect: symbolic links and `..` cannot lead out of a root; absolute paths and
unknown root names are refused; absolute root paths are replaced by the root
name in error messages and command output; writes go to a temporary file and
are renamed inside the root, so a crash does not leave a half file; a write or
edit is limited to 5 MiB; a search reads at most 1 MiB of a file.

Do not protect: bind mounts and `/proc` entries inside a root (Go documents
this); a race in which another local process swaps a directory for a link at
the very moment of a call; hard links to files outside the root made by someone
with access to both.

## The audit log

Every call is appended to a JSON-lines file in the state folder: time, call id,
tool, arguments cut to 2000 characters, duration, ok or the error. File contents
(`content`, `old`, `new`) are replaced by their length, and strings that look
like keys or passwords (`kira_...`, `Bearer ...`, `password=...`) are masked. A
command line can still hold a secret the masking does not recognise: do not let
the model see secrets. The log rotates at 10 MB and keeps 3 files.

**Changing calls are logged twice.** Before `workspace_exec`, `write`, `edit`,
`delete` and `move` run, a `begin` line (`event: begin`, call id, tool, cut
arguments) is written; the usual line with the duration and the result follows
when the call ends. A command that fills the disk, or that never returns, is
therefore in the log. If the `begin` line cannot be written the call is refused.

**It fails closed.** If an entry cannot be written (disk full, folder gone,
permission), `workspace_exec`, `write`, `edit`, `delete` and `move` are refused
with "audit log unavailable" and a loud line is written to the service log,
until a write works again; reading still works. A failed rotation keeps
appending to the current file instead of dropping entries, and an erased log
file is recreated. The log is local: the server cannot read or clear it, and
a command cannot read or write it through the file system where there is a
sandbox (a boundary on a Linux system service, best effort elsewhere: see
"Support levels"); on Windows it can. It is not signed or shipped
anywhere; someone with the worker's account outside the sandbox can edit it.

## The service unit (Linux)

`install` creates the user `iyan-worker` (no login, no home but the state
folder), the state folder and the command home (both owned by it), keeps the
configuration `root:iyan-worker 0640` (the service cannot change its own
policy) and installs a unit with `NoNewPrivileges`, `ProtectSystem=strict`
(`ReadWritePaths=` limited to the state folder, the command home and the
roots), `ProtectHome=tmpfs` (roots and read paths under `/home`, `/root` or
`/run/user` are bound back with `BindPaths=` and `BindReadOnlyPaths=`),
`PrivateTmp`, `PrivateIPC`, `InaccessiblePaths=/run/user` (the per-user session
bus and user manager are out of reach; skipped when a root or read path lies
under `/run/user`), `PrivateDevices`, `ProtectProc=invisible`, `ProcSubset=pid`,
`ProtectKernelTunables`, `ProtectKernelModules`, `ProtectKernelLogs`,
`ProtectControlGroups`, `ProtectClock`, `ProtectHostname`, `RestrictSUIDSGID`,
`LockPersonality`, `RestrictNamespaces`, an empty `CapabilityBoundingSet=`,
`RestrictAddressFamilies=AF_INET AF_INET6 AF_UNIX`,
`SystemCallArchitectures=native`, `TasksMax=512`, `UMask=0077` and
`Restart=always`. None of these options prevents Landlock, `go build` or `npm`
in the roots. `ProcSubset=pid` hides `/proc/meminfo` and `/proc/cpuinfo`: tools
that read them (some JVMs, `os.cpus()` in Node) use a fallback. `systemd-analyze
verify` accepts the unit and `systemd-analyze security --offline=true` rates it
3.0 OK (checked on systemd 257, Debian); the unit was not started under a real
systemd in that check.

Paths with a `%` are written with it doubled (systemd expands specifiers in
`ReadWritePaths=`, `BindPaths=`, `ExecStart=` and `Environment=`), and a path
with a control character (a newline) is refused in the configuration and when
the unit is made.

A per-user install (`install --user`) cannot use most of these options and runs
as you, **inside your login session**: the session bus, the systemd user
manager, your agents and your files are the account's. The Landlock sandbox
protects against accidents, and on a recent kernel (ABI 6 and 9, see above)
against most escapes, but **not against a determined one**: on an older kernel
a command can ask `systemd-run --user --pipe cat <state>/worker.key` to run
outside Landlock. `install --user` prints this warning, and `status` shows
`user session reachable` when the kernel cannot keep a command away from it.
`exec.sandbox: required` is still accepted there. Use a per-user install only
on a machine where the account has nothing else to lose, and prefer the system
install for commands that come from a model you do not control.

## The worker binary

Every command starts as `iyan-worker __exec`, before any confinement. A binary
the model can overwrite (through `workspace_write` in a root) would therefore run
as the worker on the next command. So `run`, `install`, `enroll` and `roots add`
refuse when the real path of the executable, or of any folder above it, lies
inside a root, the command home or its temporary folder (links are followed).
On a **system install** they also refuse when the executable or a folder above it
is writable by the service user (owner, group or other write bit; a sticky
folder only counts for its owner): put it under `/usr/local/bin`, owned by root.
On a **per-user install** a binary you own is allowed (it is yours; the worker
logs a warning) because the worker has no way to know where else you keep it. A user-owned
binary is a weakness on the best-effort platforms: anything that gets a command
outside the sandbox could replace it, and launchd or systemd would start the
planted file again as you, unsandboxed. On macOS `install` says so loudly; put
the binary in a root-owned folder (`/usr/local/bin`). ACLs
are not inspected, and on Windows only the location rule applies.

## Windows (experimental)

- No sandbox: commands run as the service account and can read the key.
- Allow list mode is **refused** (the interpreter and its checks target POSIX
  shells): use `off` or `shell`.
- The worker refuses to run as LocalSystem or with an elevated (administrator)
  token unless you pass `--allow-root`; `install` requires `--account <user>`
  (a limited account) and never starts the service as LocalSystem.
- `cmd.exe` is started with `NoDefaultCurrentDirectoryInExePath=1`, so a
  `git.bat` in a root is not found before the real `git`.
- This version has not been run on Windows by its authors' test suite: it
  cross-compiles and is covered by unit tests of the platform-independent
  parts only.

## What is not done

- No limit on network access, disk, CPU or memory of commands. On Linux kernels
  below ABI 6 a command can also signal other processes of the same user, the
  daemon included (the unit restarts it); on macOS signals outside the sandbox
  are refused. A command cannot read the daemon's memory on Linux (non-dumpable, and
  Landlock); on macOS this is best effort (`PT_DENY_ATTACH` and the profile's
  task port denial, not a defence against root).
- No protection of the rest of the machine from reads by commands.
- No complete boundary on macOS or in a Linux per-user install: see "Support
  levels".
- No seccomp profile, no network namespace, no container. Run the worker in a
  VM or container for a stronger boundary.
- No per-call approval on the worker itself: approval is asked in the iYan chat.
- The audit log is not signed or shipped anywhere.

## Reporting a problem

Send security reports to <security@iyan.ai>. Please do not open a
public issue for a vulnerability.
