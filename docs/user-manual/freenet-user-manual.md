<!-- cover -->
<div class="cover" markdown="1">
<img src="../../crates/core/src/bin/commands/assets/freenet_logo.svg" alt="Freenet logo" class="cover-logo"/>

# Freenet User Manual

<p class="cover-subtitle">Everything you need to install, use, check, fix, and grow with your Freenet node.</p>

<table class="cover-meta">
<tr><td>Manual revision</td><td><strong>1.41</strong></td></tr>
<tr><td>Written against Freenet</td><td><strong>v0.2.181</strong></td></tr>
<tr><td>Date</td><td><strong>2026-12-24</strong></td></tr>
<tr><td>Source</td><td><code>docs/user-manual/</code> in freenet-core</td></tr>
</table>
</div>

<div class="page-break"></div>

## About This Manual

This manual is a **living document**. It lives in the Freenet source repository
(`docs/user-manual/freenet-user-manual.md`) and is updated alongside the software
itself, so what you read here always describes a specific, named Freenet release
(see the cover page). A print-ready PDF is regenerated from this file with the
included `build-pdf.py` script.

### How updates are highlighted

Every time the manual is revised, changes are marked so returning readers can see
at a glance what is new — and so the manual doubles as a **visual growth chart**
of both the software and your own journey with it:

- <span class="badge badge-new">NEW</span> marks a section added in the current revision.
- <span class="badge badge-upd">UPDATED</span> marks a section whose content changed in the current revision.
- **Appendix E** contains the full revision history and the growth chart: which
  sections existed at each revision, and how coverage has expanded over time.

This is revision 1.4. Badges in this edition mark what changed between Freenet
v0.2.135 and v0.2.136; the previous revision's badges have been retired, and
every badge here traces to a row in Appendix E's delta ledger, which names the
release that drove it (or marks it editorial). Appendix E also keeps the
earlier revisions' ledgers, so you can see what each edition changed even
after its badges come down.

### How this manual is organized — the reader's growth path

The manual is arranged as a ladder. Start at the level that matches you today and
climb as you advance:

| Level | You want to… | Read |
|---|---|---|
| 🟢 **Newcomer** | Understand Freenet and get it running | Parts I–II |
| 🔵 **Everyday user** | Use apps, keep the node healthy | Parts II–IV |
| 🟠 **Operator** | Configure, diagnose, fix, and upgrade | Parts III–VI |
| 🔴 **Power user / developer** | Tune resources, manage secrets, monitor, build apps | Part VII |

### Conventions

- Commands you type are shown `like this`. Lines starting with `$` are typed at a
  terminal (don't type the `$`).
- `freenet` is the node binary; `fdev` is the separate developer tool.
- File paths are given for Linux first; Appendix B lists the macOS and Windows
  equivalents.
- Freenet is under active development. Where behavior is version-dependent, the
  manual says so and names the release.

<div class="page-break"></div>

# Part I — Understanding Freenet

## 1. What Freenet Is

Freenet is a peer-to-peer network that turns the computers of its users into a
single, resilient, distributed platform on which anyone can build and use
decentralized services. There are no central servers to fail, censor, or
de-platform you: every peer contributes storage, bandwidth, and computation to a
fault-tolerant collective, and every application built on Freenet is
interoperable by default.

From your point of view as a user, Freenet is deliberately boring:

1. You install a small program (the **Freenet node**, the `freenet` binary).
2. It runs quietly in the background as a system service.
3. You open Freenet applications **in your normal web browser**, served by your
   own node at a local address — no special browser, no plugins.

Under the hood, your node connects over UDP to other peers, forming a
"small-world" network that can find and synchronize data quickly without any
central index.

### 1.1 The pieces you'll encounter

| Piece | What it is |
|---|---|
| **Node (peer)** | The `freenet` program running on your machine. Stores data, routes traffic, executes contracts. |
| **Gateway** | A publicly reachable node that helps new peers join the network. Your node fetches a list of gateways from `freenet.org` on first start. |
| **Contract** | A small WebAssembly program plus its associated public state, replicated across peers. Contracts define what state is valid and how it merges — this is how Freenet keeps data consistent without servers. |
| **Delegate** | A WebAssembly program that runs **only on your node**, managing your private data and keys — never replicated to other peers. |
| **App / web app** | A normal web application (HTML/JS/WASM) published on Freenet and loaded through your local node in your browser. |
| **Dashboard** | Your node's local web page at `http://127.0.0.1:7509/`. It opens on the **Apps** tab; node status is on the **Diagnostics** tab (`#diagnostics`, since v0.2.175). |
| **WebSocket API** | The local API (port 7509) that apps and tools use to talk to your node. |

### 1.2 What Freenet is not

- It is **not** a VPN or an anonymizing proxy for the ordinary web.
- It is **not** the same software as the 1999 "Freenet" (that project is now
  called Hyphanet); this is a ground-up redesign, sometimes called "Freenet 2023"
  or Locutus during development.
- It does **not** require you to be a developer. Running a node and using apps
  needs no programming at all.

### 1.3 Where to learn more

- Website: <https://freenet.org/>
- Whitepaper (architecture deep-dive): <https://freenet.org/whitepaper/>
- Community chat (Matrix): `#freenet-locutus:matrix.org` — this is the room the
  developers actually use. Older links point at `#freenet:matrix.org`, which is
  not the project's room; if you joined that one, switch.
- Source code: <https://github.com/freenet/freenet-core>

<div class="page-break"></div>

# Part II — Getting Started

## 2. Installing Freenet

### 2.1 System requirements

- **OS:** Linux (x86_64/aarch64), macOS, or Windows.
- **Memory:** 1 GB+ available RAM recommended.
- **Disk:** since v0.2.173 hosted contract state follows the disk budget: by
  default half of the disk space available to Freenet, at most 5 GiB on a
  desktop peer (since v0.2.175) or 32 GiB on a gateway or `--hosted-mode` server
  (configurable — see §17) — plus logs and caches.
- **Network:** an ordinary internet connection. Freenet uses UDP (default port
  31337) and works behind most home routers/NAT without configuration.

### 2.2 Recommended install (Linux and macOS)

Run the official installer:

```bash
curl -fsSL https://freenet.org/install.sh | sh
```

The installer:

- downloads the latest signed release binary into `~/.local/bin/`;
- sets up a **supervised service** (systemd on Linux, launchd on macOS) so the
  node starts automatically and — crucially — **auto-updates** (see Part VI).
  On Linux it also starts the service right away (since v0.2.175);
- on Linux, prefers a system-wide service when it can elevate (root or sudo),
  otherwise installs a user service with *lingering* enabled so the node keeps
  running when you're logged out.

On a runit machine (since v0.2.180) it does not set up a service itself; it prints the `sudo ... service install --system` command to run (see "runit service" below).

**The installer checks the release signature (since v0.2.171).** `install.sh` and `install.ps1` download `SHA256SUMS.txt.sig` with the release. If it is missing they refuse to install ("SHA256SUMS.txt.sig is missing; refusing to install an unverified release."). Since v0.2.178 `install.sh` instead tries the ssh-keygen check below when the file cannot be downloaded; if it is not exactly 64 bytes they refuse with "SHA256SUMS.txt.sig has invalid length (N bytes, expected 64); refusing to install." When OpenSSL 3 or later is available (`install.sh` also looks in the usual Homebrew locations), they verify the signature against the Freenet release key built into the script. If it does not match, they stop with "Release signature verification failed for SHA256SUMS.txt ... refusing to install." Without OpenSSL 3, `install.ps1` prints "OpenSSL >= 3.0 not found on PATH; skipping ed25519 signature verification of SHA256SUMS.txt." and installs after checking only the SHA256 checksum. Before v0.2.178 `install.sh` did the same, for example on stock macOS, which ships LibreSSL. That message is gone from `install.sh`; see the next paragraph. On Windows the installer always refuses a current binary that has no Authenticode signature. It installs an older, unsigned release (from before v0.2.131) only when OpenSSL 3 has verified the manifest signature. The official Docker image build also stops if it cannot fetch and verify the signature.

**install.sh verifies the signature without OpenSSL 3 (since v0.2.178).** Each release now also includes `SHA256SUMS.txt.sshsig`, an OpenSSH signature made with the same Freenet release key. `install.sh` checks `SHA256SUMS.txt.sig` when OpenSSL 3 is installed and the file downloaded. Otherwise it checks the `.sshsig` file with `ssh-keygen -Y verify`, which needs OpenSSH 8.1 or later. Stock macOS has it, and so do Debian 11+ and Ubuntu 20.04+. If `SHA256SUMS.txt.sig` cannot be downloaded, `install.sh` prints "Could not download SHA256SUMS.txt.sig for version X." and tries ssh-keygen instead of refusing. A successful check prints "Verified SHA256SUMS.txt.sshsig with ssh-keygen (OpenSSL >= 3.0 not found)." A signature that downloads but does not match, or a `.sig` that is not exactly 64 bytes, still stops the install, for example with "Release signature verification failed for SHA256SUMS.txt (checked SHA256SUMS.txt.sshsig with ssh-keygen). ... refusing to install." RHEL, Rocky and Alma 8 have an OpenSSH too old for this, so `install.sh` also uses the `openssl3` command from EPEL (`dnf install openssl3`).

If no verifier can run, `install.sh` prints a warning block that starts "!!! The release signature was NOT verified !!!". It gives the reason: "Neither OpenSSL >= 3.0 nor ssh-keygen with '-Y verify' (OpenSSH >= 8.1) was found.", or that OpenSSL 3 was not found and the release publishes no `SHA256SUMS.txt.sshsig`. It warns that the checksum list is itself unauthenticated, so anyone able to alter the download can make the install run their code. It ends with "Continuing without verification." and install hints for your OS. The install then goes ahead, checked only against the SHA-256 checksums. If you see this block, install a verifier and re-run the installer. For OpenSSL 3: `brew install openssl@3` on macOS; the `openssl` package on Debian 12+ and Ubuntu 22.04+; `dnf install openssl3` from EPEL on RHEL/Rocky/Alma 8. For OpenSSH 8.1 or later: the `openssh-client` package on Debian 11+ and Ubuntu 20.04+. Amazon Linux 2 has neither, so update OpenSSH there or use Amazon Linux 2023. Debian 10 and Ubuntu 18.04 have neither verifier, so use a newer OS. `install.ps1` on Windows is unchanged and still needs OpenSSL 3 for this check. There is nothing to configure.

**The Linux installer starts the service for you (since v0.2.175).** Before v0.2.175, `install.sh` installed the systemd service and only told you how to start it ("Service installed! Start it with: freenet service start", or "System service installed! Start it with: sudo freenet service start --system"). Now it starts the service right after installing it. It prints "Service installed and started!" ("System service installed and started!" for a `--system` install). The closing message changed in v0.2.177; see below. If you re-run the installer while the service is running, it restarts the service so the new binary takes over ("Service restarted!" or "System service restarted!"). If a unit was already installed and you had stopped it, the installer leaves it stopped and prints only the start command. If systemd cannot start the unit, for example in a container without systemd, it warns "Could not start the user service automatically." ("system service" for `--system`), prints the manual command and still finishes the install.

**The installer looks up the latest release without the GitHub API (since v0.2.175).** `install.sh` and `install.ps1` read the latest version from the redirect at `https://github.com/freenet/freenet-core/releases/latest`. They use `api.github.com` only if that fails, so GitHub's anonymous API rate limit no longer blocks installs.

**Install and service fixes (since v0.2.175).**

- `install.sh` no longer stops with an "unbound variable" error when `SHELL` is unset (for example in a container, cron job or minimal shell) and `~/.local/bin` is not on your PATH. It prints the generic PATH instructions instead.
- On Linux, the hints `freenet service` prints for a `--system` install now use the full path to the binary, for example `sudo /home/alice/.local/bin/freenet service start --system`, quoted if needed. Before, they said `sudo freenet ...`, which usually fails with "command not found", because `sudo` does not search `~/.local/bin`. If you copy an older hint, use the full path, for example `sudo "$(command -v freenet)" service install --system`. Since v0.2.177, hints for the per-user service also show the full path unless `freenet` on your PATH is the binary just installed.
- On Windows, `freenet service status` no longer counts itself as a running node. Before, when autostart was registered, it always printed "Freenet is currently running.", even if the node had stopped. Now it prints "Freenet is not currently running." with exit code 3 unless the service wrapper or the node is actually running.

**Clearer installer output (since v0.2.177).**

- **Closing message.** When the installer started or restarted the service, the last block now begins "Freenet service started. Open http://127.0.0.1:7509/ to see your dashboard." and "(The dashboard can take a few seconds to come up.)". PATH instructions follow, only if needed, then how to uninstall. Before v0.2.177 it ended with "To run Freenet manually instead: freenet network" even when the service was already running. You never needed that command. You only start Freenet yourself (`freenet network` or `freenet service start`) when no service started it. In that case the installer still prints "To run Freenet manually instead:" and "Once running, open http://127.0.0.1:7509/ to view your Freenet dashboard."
- **Commands use the binary just installed.** The printed commands (start the service, `freenet network`, `freenet uninstall`) used to say plain `freenet`. That failed with "command not found" when `~/.local/bin` was not on your PATH yet, or ran an older copy (for example from `cargo install`) that came first on your PATH. Now the installer prints plain `freenet` only when `freenet` on your PATH is the binary it just installed. Otherwise it prints the full path, quoted if needed, for example `/home/alice/.local/bin/freenet network`. This also covers the Linux hint "Service installed! Start it with: ..." (or "Restart it with: ...") and the macOS hint "Service installed. Start it with: ...". The fallback uninstall command is on its own line after "If that does not work, use:". No printed command ends in a `# ...` comment any more, so each line pastes cleanly, also in zsh.
- **PATH instructions name your install directory.** If the install directory is not on your PATH, the installer warns "<dir> is not in your PATH". Before v0.2.177 its instructions always named `~/.local/bin`, which was wrong if you set `FREENET_INSTALL_DIR`. Now they name the real directory. For bash and zsh it prints a command such as `echo 'export PATH="/opt/freenet/bin:$PATH"' >> ~/.bashrc`, then `source ~/.bashrc`. If the directory has spaces, quotes or other special characters, it prints the quoted line for you to add to `~/.bashrc` or `~/.zshrc` yourself. For fish it prints `fish_add_path` with the directory, quoted for fish when needed. For other shells it prints the `export PATH=...` line to add to your shell configuration. With the default directory the output is unchanged. If you installed to a custom directory with an older installer and copied its PATH line, check that your shell config names that directory.

**Linux without systemd (since v0.2.179).** Before v0.2.180, Freenet's service setup supported only systemd on Linux; since v0.2.180 it also supports runit (see below). Before v0.2.179, `install.sh` on a system without systemd (Void, Alpine, Devuan, Artix and similar) still offered the service and then failed with "Service installation failed." Now it first checks that `systemctl` is on PATH and that `/run/systemd/system` exists. If not, it does not offer the service. It installs the binary and prints "This system does not use systemd (init system looks like: openrc)". The name can be openrc, s6, dinit or sysvinit (since v0.2.180 runit gets its own message, see below; in v0.2.179 runit was also named here). If it cannot tell, it says it could not tell which init system it uses. It then says Freenet's service setup supports systemd and runit on Linux, so Freenet is "installed but NOT running under a service manager" and prints a loop to run in a terminal that stays open, such as tmux or screen. The binary path in the loop is wherever the binary was installed, for example:

```sh
while :; do
  FREENET_SUPERVISED=1 ~/.local/bin/freenet network; s=$?
  case $s in
    0|43) break ;;
    47) FREENET_POST_STOP_EXIT_CODE= ~/.local/bin/freenet update --quiet || break ;;
    *) FREENET_POST_STOP_EXIT_CODE=$s ~/.local/bin/freenet update --quiet ;;
  esac
  sleep 10
done
```

The loop restarts the node after an update or a crash and runs `freenet update` between runs, so updates and crash-loop rollback still work. It stops when the node exits normally (`kill <pid>` on the node; Ctrl-C ends the whole loop). It also stops on exit 43 (another Freenet node holds the dashboard port). On exit 47 (another program holds it) it runs `freenet update` once and restarts only if a newer release was installed; otherwise it stops (since v0.2.180, see below and §8). If you copied an older loop that stopped on `0|43|47`, replace it with this one. Do not use it as a runit, s6 or OpenRC service script: stopping such a service stops the loop but leaves the node running. Nothing restarts the loop after a reboot, so start it again yourself. On runit, use the runit service instead of this loop (since v0.2.180; on runit the installer prints the service command instead of this loop). Support for other init systems is tracked in issue #5125. You get the same advice if you set `FREENET_NO_SERVICE=1` on such a system. If systemd is running but `systemctl` is not on PATH (for example under sudo or cron), the installer says "systemd is running but 'systemctl' was not found on PATH". Re-run it from a normal login shell to get the service.

**runit service (since v0.2.180).** On a Linux machine where runit, not systemd, is the running init system (Void, Artix, Debian with runit-init), `freenet service` now sets up and drives a runit service. Freenet counts a machine as runit when `/run/runit` exists and `/run/systemd/system` does not. Having the runit package installed is not enough.

runit has only system-wide services, so installing needs root. A plain `freenet service install` fails and tells you to use sudo. Use the full path, because sudo usually does not search `~/.local/bin`:

    sudo "$(command -v freenet)" service install --system

This writes `/etc/sv/freenet` (`/etc/runit/sv/freenet` on Artix). The service runs as the user who ran sudo, never as root. It is enabled by a link in runsvdir's scan directory: `/var/service` on Void, `/run/runit/service` on Artix, otherwise `/etc/service` or `/service`. The installer prints "Freenet runit service installed: ...", the user it runs as, the enable link, where the node logs go, and "Service output and restarts: /var/log/freenet/current" (svlogd output, rotated). It then prints "runit started the service, and starts it on every boot." If runit has not picked up the service within 8 seconds, it warns you to check that runsvdir scans that directory. If the scan directory is under `/run`, it warns that the link may be lost at reboot. In that case also link the service from your runlevel directory, usually `/etc/runit/runsvdir/default`. Running install again rewrites the files and tells you to restart.

`freenet service start`, `stop`, `restart`, `status` and `uninstall` use `sv` on such a machine. Run start, stop, restart and uninstall with sudo. The service follows the same rules as the systemd unit. After an update exit (42), a fast crash (45) or any other crash, it runs `freenet update`, so updates and crash rollback work (§13). An exit 42 after at least a minute of running, with nothing to update, is a routine update check and does not count as a failure. On exit 43 (another Freenet node holds the dashboard port), it stops the service. On exit 47 (another program holds the port), it backs off and retries, and checks once for a newer release before it gives up. Failed restarts wait 10 seconds, doubling up to 5 minutes. A run of 5 minutes or more clears the wait. After 50 failures in a row it stops the service and logs "giving up after 50 failures in a row; fix the cause, then run: sudo freenet service start". Read these messages in `/var/log/freenet/current`.

`install.sh` does not install the runit service itself, because that needs root. On a runit machine it now prints "This system uses runit, not systemd, so the installer did not set up a service." followed by the `sudo <path> service install --system` line to run. If the runit service is already installed (in `/etc/sv/freenet` or `/etc/runit/sv/freenet`), it prints "The Freenet runit service is installed. To run the new version now:" and a `sudo <path> service restart` line instead. On OpenRC, s6, dinit, sysvinit or an init it cannot identify, the installer still prints the terminal loop shown above, now saying "Freenet's service setup supports systemd and runit on Linux".

**Exit 47 checks for a newer release before giving up (since v0.2.180).** Exit 47 means a program that is not Freenet holds the dashboard/API port. A faulty Freenet release can also cause this exit itself, and a node that gave up never looked for a fixed release. Since v0.2.180, two setups check once before they stop:

- **The install.sh terminal loop** (shown above). On exit 47 it runs `freenet update`. If a newer release was installed, the node restarts on it. If not, the loop stops, as before. It still stops at once on exit 0 or 43.
- **The runit service.** The runit service retries a 47 with backoff. When a 47 would be the 50th failure in a row, it logs "the client API port is used by another program; checking for a newer release before giving up" and runs `freenet update` once, before it gives up. If a release was installed, it logs "exit 47: installed a newer release; restarting" and starts over with a fresh failure count. Otherwise it stops the service (`sv down`).

This check still respects an auto-update opt-out and the download limit. systemd, the macOS service, Docker and Nix are unchanged: they never run `freenet update` on exit 47. In every case, if a real program holds the port, stop it or move Freenet with `--ws-api-port` (§11.2). There is nothing to configure.

**Installer messages for system-service installs (since v0.2.179).**

- **Uninstall hint.** After a system-wide service install, the closing message says "Freenet is installed as a system service, so uninstalling it needs sudo." and prints the exact `sudo <path> uninstall` line. Before v0.2.179 it always said "Do NOT prefix these commands with 'sudo'". That is still right for a per-user install, but wrong for a system service. See Part VIII.
- **Run as root with no `SUDO_USER`.** If you run the installer from a plain root login, it no longer suggests `sudo -u <user> sh install.sh`, which fails after a `curl | sh` install because there is no local install.sh file. It tells you to log in as the non-root user (for example with `su - <user>`) and re-run `curl -fsSL https://freenet.org/install.sh | sh`.
- **When no system service can work.** This covers a root login with no `SUDO_USER`, a binary the sudo user cannot run (usually because it was installed under root's home), and an install directory the sudo user cannot write to (so the node could not replace its own binary on update). The installer explains which case it hit, tells you how to re-run it, and warns that the node will not auto-update. It no longer suggests `service install` commands that would fail.

**Faster Windows installs (since v0.2.179).** `install.ps1` no longer draws PowerShell's download progress bar. On Windows PowerShell 5.1 that bar slowed the binary download many times over. There is nothing to configure.

Two installer fixes landed in v0.2.135 that matter if the first install didn't
take cleanly:

- **SELinux file contexts are restored after the binaries are copied.** On
  Fedora, RHEL and other SELinux systems, a binary installed into a new location
  could end up with a label that stopped systemd from executing it — a failure
  that looks like a broken install rather than a policy problem. If you hit that
  before, re-running the installer now fixes it.
- **A user-level binary now gets a user-level service.** Previously the choice of
  service scope could disagree with where the binary actually lived, producing a
  service that pointed at a path it wasn't allowed to run.

You can customize it with environment variables before the command:

| Variable | Effect |
|---|---|
| `FREENET_INSTALL_DIR` | Install directory (default `~/.local/bin`) |
| `FREENET_VERSION` | Install a specific version instead of the latest |
| `FREENET_NO_SERVICE=1` | Install the binary only, **no** service. The node will not auto-update until you set up supervision. |

> **Why the service matters:** a Freenet node never replaces its own binary
> while running. When it detects a new release it *exits with code 42* and
> relies on its supervisor to run `freenet update` and restart it. Without a
> supervisor, a node detects the update, exits… and stays stopped on the old
> version. Install the service unless you know you want manual control.

### 2.3 Desktop apps: macOS and Windows <span class="badge badge-upd">UPDATED</span>

**macOS** now has a first-class app: download the DMG from
<https://freenet.org/>, drag Freenet to Applications, and launch it. The app
runs the node under a menu-bar wrapper (the same supervision — auto-update,
crash backoff, log capture — that systemd provides on Linux) and, on first
launch, automatically puts the `freenet` and `fdev` command-line tools on your
`PATH` (symlinked into `/usr/local/bin`), so the terminal commands in this
manual work without any shell configuration. *(App since v0.2.125; automatic
CLI setup since v0.2.133.)* The §2.2 installer script also still works on
macOS if you prefer a service without the app.

**No password prompt after an update (since v0.2.181).** Linking `freenet` and `fdev` into `/usr/local/bin` may need your administrator password. Earlier versions could show that dialog when the auto-updater reopened the app, often with nobody at the screen. Since v0.2.181 the app asks only on the first launch of a new install. The log then says "CLI symlink setup: asking for an administrator password (first launch)". The app tries this setup once per install. It records the attempt before the dialog appears, so it does not ask again, even if the dialog is left unanswered. If setup has not been tried yet and this is not the first launch (for example, the first launch after updating from an older version), the app links what it can without a password. If it still cannot, it writes to the wrapper log: "CLI symlink setup: not asking for an administrator password on this launch. To use freenet from Terminal, run: sudo mkdir -p /usr/local/bin && sudo ln -sf ...". If you decline the dialog, you get a desktop notification, and the log gives the same command. Run straight from the disk image, the app skips setup until a later launch. That later launch is not a first launch, so you get the logged command and no dialog. If `freenet` is "command not found" in Terminal, find that line in the log and run its command once. There is nothing to configure.

**Menu bar icon on macOS 26 (since v0.2.155).** On macOS 26, earlier versions of the app could start the node without showing the Freenet icon in the menu bar. The node ran, but you had no menu to stop or restart it. Since v0.2.155 the app's main executable is the Freenet binary itself instead of a launcher script, so the icon appears. If you turned on Launch at Login with an older version, the first start of v0.2.155 or later updates that login entry for you, and you do not need to do anything. If the update cannot be written, the old entry is kept and keeps working. If the icon is still missing after updating, quit Freenet (for example from Activity Monitor) and open Freenet.app from Applications again.

**Windows:** download the Windows installer from <https://freenet.org/>. The
node runs under a **tray application**: a Freenet icon in the system tray with
Start/Stop/Dashboard controls, with the same supervision as above. On first
launch it opens the dashboard in your browser. Since v0.2.131, Windows release
binaries are **Authenticode-signed**, so SmartScreen warnings about an unknown
publisher no longer apply to current releases.

**The Windows installer no longer wipes your PATH (since v0.2.180).** On a first install, the setup wizard adds `%LOCALAPPDATA%\Freenet\bin` to your per-user PATH, which is stored in the registry. In versions before v0.2.180, the wizard sometimes could not read your existing PATH, for example because access was denied or a registry read failed. It then treated PATH as empty and wrote back only the Freenet folder, which removed every other entry. Since v0.2.180 it changes PATH only if it read the current value successfully, or if you have no per-user PATH at all. In every other case it leaves PATH unchanged, prints a warning starting "Warning: could not add to PATH:" (if the read failed, followed by "Could not read the user PATH from the registry; leaving it unchanged: ..."), and finishes the install. Freenet then works, but `freenet` is not on your PATH. Add the folder yourself under Settings > System > About > Advanced system settings > Environment Variables, or run Freenet by its full path. In-place upgrades and `freenet update` never touch PATH. If commands such as `git` or `python` stopped working right after you installed Freenet with an older installer, your user PATH was probably replaced. Restore it from a backup or add the missing entries back by hand. There is nothing to configure.

**The Windows installer verifies `fdev` before installing it (since v0.2.172).** The setup wizard also downloads the optional `fdev` developer tool into `%LOCALAPPDATA%\Freenet\bin`. Before v0.2.172 it installed the downloaded `fdev` zip without any integrity check. Since v0.2.172 it first downloads the release's `SHA256SUMS.txt` and `SHA256SUMS.txt.sig`. It checks the signature against the Freenet release key built into the installer, and the signature is required. It then checks that the `fdev` zip matches its SHA-256 checksum. It extracts only a single `fdev.exe` from the top level of the zip and replaces the installed file atomically. If any check fails, for example because the signature file is missing or the download was altered, it leaves any existing `fdev.exe` untouched. The progress screen then shows "Developer tools skipped" without giving a reason, and the rest of the node installation continues as usual. `fdev` is only needed for development. To get it after a skip, re-run the installer later or install it with `cargo install fdev`.

**Upgrading by running a newer download on Windows (since v0.2.170).** If Freenet is installed and you run a newer `freenet.exe` from somewhere else, such as Downloads, Freenet now upgrades the installed copy in `%LOCALAPPDATA%\Freenet\bin`. Earlier versions ignored the download and started the old installed copy. It stops the service, keeps the old binary for crash-loop rollback, replaces the binary (up to three tries if antivirus holds the file), and starts the upgraded service. This happens only if the download is strictly newer. If replacing fails, you see "Warning: failed to upgrade installed Freenet binary (...), starting existing service" and the old version runs.

### 2.4 Installing from source (advanced)

With a Rust toolchain installed:

```bash
git clone https://github.com/freenet/freenet-core.git
cd freenet-core
cargo install --path crates/core     # the node:  freenet
cargo install --path crates/fdev     # dev tool:  fdev (optional)
```

Then set up the service yourself: `freenet service install` (add `--system` for
a root-owned, system-wide service). Note that **locally built ("dirty") dev
builds disable auto-update** on purpose, so an update can never clobber your
local changes.

### 2.5 Verifying the install

```bash
$ freenet --version
```

This prints the version plus the exact git commit and build timestamp — you'll
use it again in the self-check (Part IV).

### 2.6 Docker

Since v0.2.133 there is an official container image,
`ghcr.io/freenet/freenet-core`, published for every stable release
(tags: exact version like `v0.2.133`, minor series `0.2`, and `latest`;
built for `linux/amd64` and `linux/arm64`):

```bash
docker run -d --name freenet-node --network host \
    -v freenet-data:/data --restart unless-stopped \
    ghcr.io/freenet/freenet-core:latest
```

Since v0.2.165, `latest` points to the highest published stable release, and `0.2` to the highest stable 0.2.x release. Re-publishing an older release, for example to rebuild its image, adds only that release's own version tags (`v0.2.NNN` and `0.2.NNN`). It no longer moves `latest` or `0.2` back to that older version. Prereleases never move either tag. `latest` never moves backwards, but if the publish step could not list the releases, it leaves `latest` and `0.2` where they were until a maintainer re-runs the publish, so they can lag a new release. If you want a container to stay on one version, use the exact version tag.

Then open `http://127.0.0.1:7509/` as usual. Three things to know:

- **The container self-updates.** The image's entrypoint plays the supervisor
  role (§2.2): it catches the node's exit-42 "update me" signal, applies the
  update, and restarts. You do not need Watchtower, cron, or manual
  `docker pull` to stay current — a container started once keeps itself
  up to date.
- The node runs from `/data/bin/freenet` on the **volume**, not from the image
  layer, so applied updates survive `docker compose down && up`. On start, the
  newer of (image binary, volume binary) wins — pulling a newer image never
  rolls a self-updated node backwards.
- `docker exec freenet-node freenet --version` reports the version actually
  running, which may be ahead of what the image shipped with.

A ready-made `docker-compose.yml` lives in `docker/freenet-node/` in the
source repository, alongside the full container documentation.

**Running your own gateway in Docker (since v0.2.172).** The source repository also has `docker/freenet-gateway/`, a gateway image you build yourself. It is not published to ghcr.io. Since v0.2.172 the build no longer compiles Freenet from the latest source. It downloads the released binary for `FREENET_VERSION` and checks it against the release's `SHA256SUMS.txt` and its signature. `FREENET_VERSION` is a release tag such as `v0.2.172`, and the default is `latest`. If the signature cannot be fetched or does not verify, the build stops with "refusing to build an unverified image". The gateway runs as user `freenet` (uid/gid 1000), not root. All its state lives on the `/data` volume: the transport key at `/data/keys/transport-keypair.pem`, plus `/data/config`, `/data/node` and `/data/logs`. Logs go to `docker logs` at level `info`, where earlier images logged at debug. Set `PUBLIC_NETWORK_ADDRESS` to your gateway's public IP address, not a hostname. The compose default of `0.0.0.0` is only for local testing. Unlike the node image, the gateway does not update itself, because it runs with `--disable-auto-update`. To upgrade, rebuild with a newer release tag, for example `FREENET_VERSION=v0.2.172 docker compose build`. If you are upgrading a gateway built before v0.2.172, the old volume belongs to root. Run `chown -R 1000:1000` on it first, or the container exits with "Error: cannot create or write to ... as uid 1000". Your existing transport key stays at the same place in the volume, so the gateway keeps its identity.

### 2.7 Nix

*New in v0.2.136.* Nix is now a **supported deployment path**, not merely a way
to get a compiler:

```bash
nix run github:freenet/freenet-core          # the supervised, self-updating node
nix build github:freenet/freenet-core#freenet  # build only: the bare binary
nix develop                                   # dev shell: pinned toolchain, nextest, …
```

**The distinction between the two outputs is the whole point, and it is easy to
get wrong:**

| Output | Auto-updates | Use it for |
|---|---|---|
| `packages.freenet-node` (also `packages.default`) | **Yes** | Running a peer. The only supported way to do that. |
| `packages.freenet` | **No** | Building and development only — CI, `nix develop`, packaging. |

`packages.freenet` is *just the binary*: nothing seeds it into a writable
location and nothing restarts it, so a peer started from it never updates
itself and will fall behind the network's compatibility floor (§13).

> **The overlay trap.** If you apply `overlays.default`, `pkgs.freenet` is the
> **bare** binary. Writing `environment.systemPackages = [ pkgs.freenet ];` puts
> a `freenet` on every user's PATH that carries no supervisor, never updates
> itself, and says nothing about either. Use `pkgs.freenet-node` for anything
> that runs a peer.

**Why the self-updating node doesn't run from `/nix/store`.** `freenet update`
replaces the *running* binary in place, and the Nix store is read-only — so the
updater cannot run from a store path. Rather than make Nix the updater,
`freenet-node` seeds the Nix-built binary once into a mutable state directory
(`$STATE_DIRECTORY/bin/freenet` under systemd, otherwise
`${XDG_STATE_HOME:-$HOME/.local/state}/freenet/bin/freenet`) and supervises it
from there. Arguments are forwarded, so `nix run … -- --config-dir /srv/freenet`
works as you'd expect. The older name `freenet-autoupdate` still works as an
alias.

**On NixOS, use the module (v0.2.140).** The flake now exports
`nixosModules.default`, which runs the supervised, self-updating peer as a
system service for you:

```nix
modules = [
  ./configuration.nix
  freenet.nixosModules.default
  { services.freenet-node.enable = true; }
];
```

| Option | Default | Meaning |
|---|---|---|
| `services.freenet-node.enable` | `false` | Run the peer as `freenet-node.service`. |
| `services.freenet-node.package` | the flake's `freenet-node` | Must provide `bin/freenet-node`; the bare `freenet` package has no supervisor. |
| `services.freenet-node.extraArgs` | `[ ]` | Passed through to `freenet network`. |

State lives in `/var/lib/freenet` (mode 0700, because the config directory holds
the node's keys), which is also the `freenet` user's home.

> **The name trap.** It is `services.freenet-node`, **not** `services.freenet`.
> In nixpkgs, `services.freenet` is an alias for `services.hyphanet` — the
> unrelated Java project once called Freenet. Enabling the wrong one gives you a
> working service for a different network, with nothing to tell you so.

**If you write the systemd unit yourself, keep the service user's `home`.** The
node keeps its auto-update state — the crash-probation marker, the known-good
rollback snapshot, the known-bad version pin — under the service user's home. A
NixOS user declared without `home` gets `/var/empty`, where every write fails
and **crash-loop rollback (§13) is silently off**. Since v0.2.140 the node falls
back to `$STATE_DIRECTORY` when the home is unusable, but only systemd sets that
variable — so a manual `freenet update` run from a shell must be given it
explicitly, or it will neither see the node's known-bad pin nor clear its
failure counter:

```bash
sudo -u freenet STATE_DIRECTORY=/var/lib/freenet /var/lib/freenet/bin/freenet update
sudo systemctl restart freenet-node   # a manual update replaces the binary, not the running process
```

Seeding from a release older than v0.2.140 runs a binary without that fallback
first, so setting `home` is still worth doing.

Full details are in `docs/nix.md` in the source repository.

## 3. First Run and the Dashboard <span class="badge badge-upd">UPDATED</span>

If you installed with the service (the default), the node is already running.
Open the **dashboard**:

> **http://127.0.0.1:7509/**

The dashboard is served by your own node, on your own machine — it works even
though it's "a website" because your node includes a small local web server.
From here you can see node status and launch Freenet applications. The
dashboard has grown considerably since v0.2.123: it now shows a **measured GET
success rate** (real fetch outcomes, not a synthetic health verdict), offers a
**per-contract detail page** at `/contract/{key}` for anything your node hosts,
follows your OS light/dark theme, and its tables filter and collapse for small
screens.

**Apps and Diagnostics tabs (since v0.2.175).** The dashboard now has two tabs and opens on **Apps**. The Apps tab lists the Freenet apps (Atlas, River Chat, Freenet Mail, Delta, Ghostkey Identity Vault, freenet.org). It also holds the **Apps and permissions** card and, below it since v0.2.177, the **Import your data** card. Hosted nodes do not show the Apps and permissions card. Every other card in this section is now on the **Diagnostics** tab: node status, peers, **Data Transfer** (with the live chart and the upload limit control), hosting, ban list, contracts and operations. When the node needs attention, a short notice appears at the top of the Apps tab with a **View diagnostics** link. Examples:

- while it starts or connects: "Starting up...";
- when degraded: "Only connected to gateways: no peer-to-peer connections yet" or "Connected, but NAT traversal is failing";
- when in trouble: since v0.2.181, "Unable to connect to Freenet. Your internet connection may be down, or something may be blocking UDP port &lt;port&gt;. Try these in order:", then three steps: check that this computer is online; allow Freenet to use that UDP port in this computer's firewall; forward that UDP port to this computer on your router. It ends "Freenet keeps trying to connect in the meantime." &lt;port&gt; is your node's own peer port (for example 31337). Before v0.2.181 this read "Unable to connect: check firewall and network settings". On a version mismatch you see only "Version mismatch: this Freenet is older than the network needs. It normally updates itself; to update now, run freenet update, or download the latest from freenet.org." (since v0.2.178; before: "Version mismatch: update required"). A node started with `freenet local` shows "This node runs in local mode, so it does not connect to other peers.";
- on a healthy node with a resource problem: "Compile isolation is requested but not running on this node" or "Node is short of memory under its service limit".

**Dashboard wording (since v0.2.177).** When your node has connections, the browser tab title reads "Freenet: 4 peers" ("Freenet: 1 peer" for one). It used to read "(4) Dashboard", which looked like unread messages. A node in trouble still shows "⚠ Dashboard", and one still trying to connect shows "⚡ Dashboard". Once your node knows its external address, the status card adds: "Peers you connect to can see your IP address, and the Peers list below shows theirs. Freenet is not an anonymity network." with a link to the FAQ. This is not new behaviour; the dashboard now says it. If some NAT hole-punch attempts failed but not all, the card adds "Failed attempts are normal: many peers sit behind routers that block unsolicited connections, and your node keeps trying others." You can ignore occasional failures. If every attempt fails, you get the port-forwarding advice as before. Since v0.2.181 these lines are not shown while the red "Unable to connect" message is up (see below).

**One cause when disconnected (since v0.2.181).** When your node has no peers, the Apps notice and the Diagnostics status card show the same message and steps. While that red message shows, the card no longer adds "Failed attempts are normal" or a separate "All NAT traversal attempts have failed" line. On a version mismatch the dashboard does not suggest opening a port and does not show "Port may be blocked": update instead. In the failure list, a gateway that failed several times shows on one line with a count, such as "(3 times)". Only the last 20 failures are kept, so "(20+ times)" is a minimum. There is nothing to configure.

**The dashboard says when your node stops answering (since v0.2.181).** An open dashboard page refreshes from your node every 5 seconds (every 60 seconds in a background tab). Before v0.2.181, if the node crashed, hung or was stopped, the page kept showing its last numbers, so a dead node could look healthy. Now, after three failed refreshes in a row, a red notice appears under the header: "This page cannot reach the Freenet node. The node last answered &lt;time&gt;, and the numbers below are from then. This page will update by itself when the node answers again." The time is shown in your browser's local format. The tab title becomes "⚠ Node not responding", the tab icon a red circle with a white cross, and the uptime reads "Not responding". In a visible tab this usually takes about 15 seconds after a crash and about 45 seconds after a hang. Switching back to the tab triggers a refresh, so it can be sooner. A background tab makes up to two quick retries, so its title usually changes sooner than 60 seconds. The notice shows on every dashboard page and clears by itself once the node answers. If you see it, check that Freenet is running (`freenet service status`, or your service logs) and restart it if needed. One slow refresh does not trigger it. There is nothing to configure.

Otherwise the Apps tab shows no status. To open the diagnostics directly, go to `http://127.0.0.1:7509/#diagnostics`. Bookmark it if you check your node often. `#apps` opens the Apps tab. The dashboard remembers your tab until you close that browser tab, and the refresh every few seconds keeps you on it. The cards themselves are unchanged, and there is nothing to configure. When the rest of this manual names a dashboard card, look for it on the Diagnostics tab.

**Known apps shown by name (since v0.2.181).** On the Apps tab the app list now sits under the heading **Apps** (before: "Freenet Links"), and each app has a one-line description. The same six apps are now named wherever their contracts appear on the Diagnostics tab. In the Hosted and Subscribed tables the name comes before the short contract key. The Subscribed filter box matches the name, so typing "River" finds River Chat. The Hosted table normally shows its first 20 rows. It now always lists these apps too, wherever they rank. If that adds rows, the footer adds ", plus N from the Apps tab". A known app's contract page shows the name in its heading and tab title, with an **Open &lt;name&gt;** link. Names come only from a list built into Freenet that matches the whole contract key. A contract's own claims are never used, so a look-alike with a different key shows only its key. There is nothing to configure.

**Peer pages, and the new `/routing` page (v0.2.142).** Each peer your node is
connected to has its own page (`/peer/{address}`, since v0.2.136). In v0.2.142
it was redesigned around one question: *what has your node learned about this
peer?* It compares the peer with what distance alone would predict — how much
slower or faster it replies, how often its requests fail — and with your
node's other peers, and it shows how often the peer was a candidate in a
routing decision and how often it was actually chosen. Until a peer has
handled enough requests, the page says so plainly (*"Still learning about this
peer"*) instead of drawing a confident chart from a handful of data points.
Since v0.2.143 the same plain speech covers the opposite case: when your node
has enough data but sees **no measurable difference** between its peers, the
page says exactly that — *"No measurable difference between your peers'
response times yet"* (and likewise for failure rates) — rather than drawing a
chart that implies a ranking the node hasn't learned. That is normal on a
young or quiet node, not a fault.

The network-wide picture moved to a new page, **`/routing`**: how much the
router has learned overall and how good its predictions are across all peers.
That is now where the **skill score** lives — how much better the router's
estimates are than assuming nothing, with a negative score still spelled out in
words rather than shown as a bare `-0.43`. *Earlier editions described that
score as the headline of each peer page; since v0.2.142 it isn't.*

Since v0.2.138 the dashboard also carries an **Apps and permissions** card (on the Apps tab since v0.2.175),
linking to `/permission/apps` — the page listing every permission you have
granted an app, with a button to revoke any of them. §4.1 explains what those
permissions are and when you will be asked for one. (That page had no way back
to the dashboard when it shipped; v0.2.139 adds the link.)

**A live bandwidth chart (since v0.2.145).** The **Data Transfer** card now has a section called *"Transfer rate, last minute"*. It charts your node's upload and download rates over the last 60 seconds, measured once a second, and shows the latest figures above the chart (*"Latest: Upload … Download …"*). This lets you see what your node is doing right now, where before you only had lifetime totals. Use it to check whether a slow app or a busy connection is Freenet's doing. On a desktop-width screen, hover over the chart to read any single second. Just after the node starts, the section reads *"Measuring transfer rates…"* until it has two readings. If the newest reading is more than 3 seconds old, the figures carry *"as of N s ago"* so you don't mistake a stalled reading for the current rate. The chart counts Freenet traffic only, as encrypted UDP datagrams without UDP or IP headers, so it will read a little lower than your router or OS counters. The rates use decimal units (1 KB/s = 1,000 bytes per second), while the card's lifetime totals above them use binary units. The measurement stays on your machine: it sends nothing to the project's telemetry, and there is nothing to configure.

**Set an upload limit from the dashboard (since v0.2.169).** On a node running on your own machine, the **Data Transfer** card has an upload limit control. Pick **Unlimited** (no cap), **Home** (1 MB/s, the default on an ordinary peer since v0.2.172), **Shared / Slow** (500 KB/s) or **Mobile / Metered** (250 KB/s), or click **Custom…** to enter your own speed. The new limit takes effect at once, without a restart. It works the same as `total-bandwidth-limit` described under "Capping your node's upload". The dashboard also saves it to your `config.toml` as `total_bandwidth_limit`, so it still applies after a restart. Since v0.2.172, choosing Unlimited writes `total_bandwidth_limit = 0` instead of removing the key, because an unset key now means the 1 MB/s default. Any limit you save also removes a `bandwidth_limit` / `bandwidth-limit` line. If you pass `--total-bandwidth-limit` on the command line, that flag may override the saved value at the next start. If your limit is below what the node needs for its connection limit, the card warns: "Below recommended … for this node's connection limit; transfers may be slow." The control does not appear on hosted nodes. Only the dashboard itself, opened from the same machine, can change the limit: requests from another machine, another website or another local port are refused.

**Daily and monthly totals (since v0.2.169).** The same card now shows **Today** and **This month**, each as "… up / … down". The day and month follow your computer's local clock. The figures are saved in `transfer_totals.json` in the node's data directory and survive restarts. The file keeps the last 62 days. If it is damaged, the node logs "Failed to parse transfer_totals.json; starting fresh" and counts from zero. These totals stay on your machine and are not sent anywhere.

**Download totals now include QUIC (since v0.2.162).** Before v0.2.162, data your node received over QUIC was not added to the **Data Transfer** card's lifetime Download total or to each peer's received bytes. Data it sent over QUIC was counted in Upload. A default node has sent data over QUIC since v0.2.158 (§6.2), so Download could read well under half of Upload when real traffic was much more even. Now QUIC data is counted on both sides. Expect the Download total to grow faster after you upgrade. Received QUIC traffic is counted as the data it carries, not the whole packet, so it reads a few percent low (about 4% on a large transfer). There is nothing to configure.

**Per-peer byte counts start fresh on each connection (since v0.2.176).** The peer list shows the bytes your node sent to and received from each connected peer. Earlier versions cleared a peer's counts when it disconnected. But late traffic from the old connection, such as a closing message, could bring the old count back, so a reconnected peer could show bytes from its earlier connection. Since v0.2.176, counts are cleared when the peer's last connection closes, and late traffic from it is ignored until a new connection starts. Separately, short-lived peer connections that drop are now removed from the peer list, where earlier versions could keep showing them. The lifetime, Today and This month totals are not affected. There is nothing to configure.

**Dashboard labels corrected (since v0.2.181).** Some Diagnostics figures were labelled as something they were not. Since v0.2.181:

- The node status tile **Conn attempts** is now **Failed connection attempts**. It only ever counted failures. With no connections, the line under it now reads, for example, *"3 connection attempts have failed since this node started 2m ago. Retrying..."* (before: *"Attempted 3 connection(s) over 2m"*). If nothing has failed, the line is hidden.
- The **Data Transfer** card says which period each number covers. **Uploaded** and **Downloaded** sit under *"Since this node started"*. With telemetry on, the node resets its other transfer counters at each telemetry report. The remaining rows (**Fastest upload**, **Uploads (avg time)**, RTT and cwnd) then sit under a second heading, such as *"Recorded in the last 23s"*. With telemetry off, one heading covers every row.
- The upload peak, once shown as "(peak …/s)" in the Uploaded line, is now its own row, **Fastest upload**. The cwnd row shows **avg/min** only. The **LEDBAT slowdowns** row is gone. The cwnd peak and the slowdown count could include values from before the period, so they did not match it.
- If you open the dashboard before the node knows its identity, the peer ID and public key in the header show "?". They now fill in, with their copy buttons, at the next refresh. You no longer need to reload.

**Red no longer means "normal" (v0.2.141).** Until this release the dashboard
painted some perfectly ordinary states in warning colours: the operations
failure count was always red, *even when it read 0*, and a contract marked
"next to evict" was orange on a node far below its budget. Both are now neutral.
A full hosting cache is labelled *"Full is normal here"* rather than coloured,
because a cache is supposed to fill. The practical rule: if you learned to
ignore red on the dashboard, unlearn it. Red now means something.

**Failures are not called "(normal)" when your node is degraded (since v0.2.179).** While the dashboard shows the gateway-only or blocked-NAT firewall warning, connection failures are no longer muted or labelled "(normal)". The note about a few failed NAT attempts is hidden while the gateway-only warning shows, because it contradicted that warning.

**"Version mismatch" on the dashboard.** If a gateway refuses your node because the gateway runs a newer Freenet version, the node logs "Version incompatibility with gateway", followed by your version and the gateway's version. The dashboard shows your version and the version the gateway requires. Since v0.2.178 the dashboard then says: "Freenet normally updates itself. To update now, run `freenet update`, or download the latest from freenet.org." The log gives the same advice in its own words. A source-build command follows, on a line starting "If you built Freenet from source:". On the dashboard it is `cargo install --force freenet --version X.Y.Z`. In the log it is `git pull && cargo install --path crates/core`. Use these only if you built Freenet from source with cargo. If you used the installer, the service, Docker or Nix, ignore them. Before v0.2.178 both the log and the dashboard told everyone to use `cargo install`. Since v0.2.165, the dashboard command appears only when both your version and the gateway's are normal version numbers, such as `0.2.166` or `1.2.3-rc.1`, of at most 64 characters, and the gateway's version is newer than yours. If the gateway sends anything else, for example extra text after the version, the dashboard says "the gateway reported a version this node could not read. Freenet normally updates itself; to update now, run `freenet update`, or download the latest from freenet.org." It shows no command in that case. (Before v0.2.178 this message read "Update Freenet to the latest release.") Do not type in a version or other text taken from a gateway's message. Since v0.2.178 the status card and the notice at the top of the Apps tab read "Version mismatch: this Freenet is older than the network needs. It normally updates itself; to update now, run freenet update, or download the latest from freenet.org." Before that they read "Version mismatch: update required". If the peer's version is older than yours, the dashboard says the peer "runs an incompatible version" and does not tell you to install anything. From v0.2.165 on, a node reports a connection failure with the cause "remote reported an unrecognised protocol version" when a peer sends an unreadable version. It also keeps only the first 64 characters of any other error text a peer sends. There is nothing to configure.

**Dashboard framing and slow apps (since v0.2.170).** Other websites can no longer show your dashboard inside a frame (`X-Frame-Options: DENY`, `frame-ancestors 'none'`). This stops a page from tricking you into clicking dashboard buttons. Opening `http://127.0.0.1:7509/` directly works as before. Each app connected to the local API can now have at most 1024 replies waiting. If an app stops reading and its queue fills, the node closes that one connection and logs a WARN such as "Dropping slow WebSocket client: response queue full" (or "... during subscription setup") or "Dropping slow HTTP client whose response queue is full". Other apps are not affected. The dropped app must reconnect.

**No false "update required" from older peers (since v0.2.165).** Before v0.2.165, a peer still running an older release could refuse a connection from your up-to-date node. When that happened, the dashboard status card could say *"update required"* and offer a `cargo install` command for that *older* version, and the refusal could turn your node's health to trouble. Your node did not need updating, and running that command would have downgraded it. Since v0.2.165 the dashboard shows a version mismatch (worded "update required" before v0.2.178) only when the peer that refused you runs a newer version than yours. A refusal from an older peer appears as an ordinary connection failure, for example *"peer runs an outdated version 0.2.117 and refused this connection"* or *"peer runs an incompatible version 0.2.117 (this node runs 0.2.165)"*, and on its own it no longer turns health to trouble. Your node keeps connecting to other peers as before, and the refusal does not trigger an auto-update. There is nothing to configure. If you see a version mismatch on v0.2.165 or later, check the version it names. It should be newer than the one `freenet --version` prints. If it is, run `freenet update` or download the latest release from freenet.org.

If you skipped the service, you can run a node in the foreground:

```bash
$ freenet network
```

Leave it running in that terminal and open the dashboard as above. (`freenet`
with no subcommand does the same thing — network mode is the default.)

The first startup fetches the current **gateway list** from
`https://freenet.org/keys/gateways.toml` (if that fetch fails, it uses its
cached copy plus the gateways built into the binary; see §11.4), connects to a
gateway (over QUIC when the gateway supports it, otherwise UDP; see §8), and joins the network. Within a short time the node acquires peer connections of its
own and no longer depends on the gateway.

**Faster rejoining after a restart or sleep (since v0.2.173).** On restart your node first reconnects directly to peers it knew before. This now works, and each success is logged at INFO as "Reconnected to cached peer". After sleep, the node drops its old connections and rejoins from scratch, and frees gateway slots held by failed join attempts. A node with no peers that finds gateways blocked this way logs one WARN, "Fully isolated: cleared stale gateway reservations to unblock recovery", which means recovery is working.

**Joining when nearby peers are full or unreachable (since v0.2.175).** A new node joins by asking a gateway, or another peer, to pass its request on to peers near the node's place on the network. Those peers then try to reach the new node, often by UDP hole punching. Before v0.2.175, two cases could leave a node with no ring connection at all: every peer answered "rejected" because it was full, or a strict home or mobile router dropped every hole-punch attempt. The node could keep retrying for a long time. Since v0.2.175, the first peer the request reached (usually the gateway) counts these failures. After 3 failed attempts for the same node within 10 minutes, it connects to the node itself. The node then has a first connection and can find better peers from there. Other peers can still connect to it later. There is nothing to configure.

If you run a gateway, this is limited so it cannot fill your node. It applies only to requests that look like a real first join. It stops once your node already holds three quarters of `max-number-of-connections`. It takes at most 2 joiners per IPv4 address (or IPv6 /48), both at a time and per 10 minutes. It admits at most one tenth of `max-number-of-connections` per 10 minutes (20 on a gateway with 200 connections), and at most half of that for full-peer rejections. Blocked addresses are still refused. After repeated rejections the gateway logs at INFO "CONNECT relay: accepting joiner locally at first hop after repeated rejections (#6735)". After failed hole punches it logs only at DEBUG: "connect: first hop accepting stranded joiner locally (#6247, #6735)". An occasional line is normal. A steady stream of the DEBUG line means many joiners sit behind NATs that other peers cannot get through.

**Fewer failed joins on unreliable networks (since v0.2.176).** When a gateway admits your node, or a peer accepts it again after a restart, it waits up to 5 seconds for your node to confirm. Before v0.2.176, the first packet to arrive decided the result. If that packet was not encrypted under this attempt's session key, for example a late or duplicate packet from an earlier attempt, the attempt failed at once with "invalid symmetric key". Now such packets are ignored and logged only at DEBUG as "Dropped a packet not encrypted under the inbound key". They do not extend the 5-second limit. If no valid confirmation arrives in time, the attempt still fails with "connection timed out waiting for response". There is nothing to configure.

**Dead peers no longer hold connection slots (since v0.2.174).** Sometimes the node kept a peer in its routing table after the connection to it was gone. That entry still counted toward your connection limit, so a full node could turn away useful new peers. Since v0.2.174 the node removes such entries, unless something is still pending for them, and logs "Removed a ring entry that has no transport" (INFO after a failed dial or replacement, WARN from the periodic check; report a steady stream of WARNs).

**New look (since v0.2.172).** The dashboard and its peer, contract and routing pages now use the Freenet visual style, with the Freenet logo and new fonts (Inter and IBM Plex Mono). The pages follow your system's light or dark setting and are dark if your system has no preference. If you choose light or dark yourself, the dashboard remembers that choice in your browser and uses it instead of the system setting. The colours in the network ring follow the theme, and flagged contracts are now marked by size and shape instead of a glow. The fonts and logo are built into the node and served by it under `/dashboard-assets/`, so the dashboard still loads nothing from the internet. The cards, controls and settings are unchanged.

## 4. Using Freenet Applications <span class="badge badge-upd">UPDATED</span>

Freenet apps are ordinary web apps loaded through your node. The flagship
application today is **River** (<https://freenet.org/>) — decentralized group
chat with invitation-based rooms, no server, no account with any company.

General pattern for any Freenet app:

1. Make sure your node is running (dashboard loads).
2. Open the app's local URL in your browser (linked from the dashboard or from
   the app's own site).
3. The app talks to your node over the local WebSocket API; your node fetches
   and synchronizes the app's contracts with the network.

Because apps run against *your* node, they keep working as long as your node
does — there is no "server down" failure mode, only your own machine.

**What an app tells you when something goes wrong (v0.2.134).** Three
long-standing cases where the node reported the wrong thing to the app were
fixed in this release. They need no action from you; they matter because an app
that looked broken may simply have been mis-reported:

- A large upload sent in chunks (a "streaming PUT") could be reported as failed
  when it had in fact been stored — the internal watchdog outlived the success
  reply. Such uploads now report success.
- A contract already stored on your node could be reported as unavailable when
  an unrelated network fetch failed transiently. Local state is no longer
  suppressed by a passing network error.
- Delegate failures (the programs that hold your private keys and data) are now
  propagated to the app instead of being swallowed, and delegates that subscribe
  to a contract are notified when its state is first installed rather than only
  on later changes. An app that seemed to hang on first use should now either
  work or tell you why.

**Clearer app errors and faster recovery from delegate failures (since v0.2.173).**

- Apps that talk to your node in the compact binary (Flatbuffers) format now get a readable error when a request fails. Before, the error reply could be garbled.
- When a delegate keeps failing, your node briefly refuses further requests to it. It logs `Rejecting delegate request due to repeated failures (retry after backoff)` once per backoff period, and repeats only at debug level. Installing a delegate is tracked separately from using it, so a failed call to a missing delegate no longer stops the app from installing it again. One successful response ends the wait right away.
- If your node is too busy to accept a contract or delegate request, the app gets a refusal it can retry later. The node logs `Refused a contract-handler event: its admission lane is full`, but only now and then, not once per refusal.
- If a web app's files cannot be unpacked, your node logs `web archive not unpacked: ...` and remembers that this version is broken. A reload shows the error at once instead of unpacking again. When the app publishes a new version, your node tries again.
- When a delegate fails or cannot be found, the node logs the ERROR where it happened. The copies at the client and contract layers are now DEBUG, so you should see fewer duplicate ERROR lines. "GET with subscribe=true but no subscription_listener" is no longer a WARN; it is normal for HTTP clients.

- Since v0.2.181 two internal contract-handler queues have fixed size limits (4096 replies to apps, 65,536 disconnect and eviction events). A node that cannot keep up logs once "A contract-handler queue is half full: its consumer is not keeping up.", and a dropped reply logs "Dropped a client response: the client event loop is not taking responses and its queue is full" (at counts 1, 2, 4, 8...); the app should retry. If you see that line often, your node is overloaded: report it with your logs.

**Large uploads from one connection are queued (since v0.2.177).** An upload is "large" (a streaming PUT) when its data, code and parameters together are over the streaming threshold, 64 KiB by default. Most uploads that include contract code are. Before v0.2.177 an app could start any number at once, and on a slow link a burst of about a hundred made them all time out, along with other apps' uploads. Now each client connection runs at most 4 large uploads at a time, and up to 64 more wait their turn in order. A burst still completes, just more slowly. Past that, the extra uploads are refused with an error containing "too many streaming PUTs queued for this client (4 in flight, 64 waiting); retry once some have completed", and the node logs "Refused a streaming PUT: the client has too many queued" at INFO. While a contract's upload waits, that connection's reads, subscriptions and updates of the same contract wait until the upload starts. Small uploads, other connections and delegates are not held back. A closed connection's waiting uploads are dropped. The 4 and 64 limits are fixed.

**Apps can go fullscreen (v0.2.136).** The sandbox your node runs an app in now
permits fullscreen, so a Freenet app can fill the screen like any ordinary web
app. A second fix in the same release means a **streaming upload that fails
while being relayed now reports the failure upstream instead of going quiet** —
the same class of "looked like a hang, was actually an unreported error" that
§4's earlier fixes addressed.

**App downloads work in Firefox and Safari (since v0.2.181).** Before v0.2.181, when an app saved a file to your computer (an "Export" or "Backup" button, for example), nothing happened in Firefox or Safari. No file arrived and no error showed. Chromium browsers were not affected. The page your node wraps around each app did not allow `blob:` links, which browsers use for files an app creates. Since v0.2.181 it does, so the download arrives as usual. The app's sandbox is otherwise unchanged. There is nothing to configure. If a save button still does nothing, check that your node runs v0.2.181 or later (`freenet --version`) and reload the app.

**Delegates can reach the network now (v0.2.135).** Previously a delegate — the
part of an app that runs only on your machine and holds your private data — could
only see contract state your node already had. Delegates can now perform GET and
SUBSCRIBE over the network, so an app's private half can fetch and follow
contracts directly instead of routing everything through its web front-end.
Expect apps to feel less dependent on having a browser tab open.

Two limits worth knowing, because an app may bump into them rather than fail
outright. A single delegate may subscribe to at most **256 contracts**, and when
it reaches that ceiling the node **evicts its least-recently-notified
subscription** rather than refusing the new one — so a busy subscription stays
live while a dormant one is quietly dropped. The cap is deliberately **not
configurable**: a tunable limit would mean the same app works on some peers and
not others, which is precisely the non-uniformity Freenet avoids.

**Contracts a delegate creates are now published (since v0.2.181).** A delegate can store a contract by PUTting it. Before v0.2.181, your node saved the contract and reported success, but only sent it to nodes that already had it. A brand-new contract has none, so it stayed on your node alone. Others could not find it, and it was lost if your node went away. Since v0.2.181 your node also publishes the contract to the network after saving it.

The delegate gets its answer once the contract is saved locally. Publishing happens in the background. If your node has not joined the network yet, it waits, for up to 24 hours. Your own apps can still read the contract meanwhile. A failed publish is retried a few times, about 8 minutes in total, with waits growing from about 15 seconds to about 4 minutes. At most 8 publishes run at once (4 per delegate), and up to 1024 more can wait (256 per delegate). When the queue is full, the delegate's PUT fails with "contract stored on this node but not published: too many contracts are waiting to be published". The contract is still saved, and the app should try again. These limits are fixed.

Log lines you may see: INFO "A contract a delegate PUT will be published once this node has joined"; WARN "Giving up on publishing a contract a delegate PUT" (or "...: this node has not joined"); WARN "Not publishing a contract a delegate PUT" if the contract was banned meanwhile. An occasional give-up usually means a poor connection. If you see many, check your node's connectivity.

**Delegate subscriptions now survive a restart (v0.2.137).** Until this release,
restarting your node silently dropped every subscription a delegate held: the
private half of an app stopped being notified of contract changes until
something re-subscribed it. Those subscriptions are now written to disk and
replayed at startup, so notifications come back on their own.

Four details are worth knowing, because "on their own" is not the same as
instantly:

- **There is a warm-up, except for contracts you already host.** For other
  contracts the node waits roughly **15 seconds** after starting before it
  re-establishes the first subscription — long enough to have joined the ring —
  then works through them one at a time. A delegate that looks quiet in the
  first few seconds after a restart is not broken.
- **Hosted contracts skip the warm-up (since v0.2.176).** If your node already
  hosts the contract, with its code in the local contract store and its state on
  disk, and the contract is not banned, the node re-establishes the subscription
  straight away during startup, before it handles network traffic. From then on
  the contract counts as in use by a local client, not as an unsubscribed copy,
  so eviction leaves it alone in the minutes after a restart. The upstream
  subscription is renewed later by the normal renewal cycle. When at least one is
  handled this way, the log shows `Re-established restored delegate subscriptions
  for hosted contracts locally`, with counts `established` and `left_for_network`.
- **Two ceilings.** At most **4096** subscriptions are kept on disk, and at most
  **512** are re-established *over the network* per boot. Subscriptions handled
  locally for hosted contracts do not count toward the 512. Anything past 512 is
  still restored locally, so a contract your own node updates still notifies the
  delegate; it simply doesn't get its network subscription back until a later
  boot or until the app re-subscribes.
- **Upgrading a delegate starts it over.** A new version of a delegate is a new
  key, and subscriptions deliberately do not migrate to it. After an app updates
  its delegate, expect that delegate to re-subscribe from scratch.

**Apps with many subscriptions keep getting updates (since v0.2.181).** Your node holds each subscription as an 8-minute lease and renews it every 2 minutes. Before v0.2.181 it renewed at most 10 subscriptions every 30 seconds. If an app subscribed to many contracts at once (one app can hold up to 500), only about 40 were renewed in time. The rest expired silently, and the app stopped getting updates for them until it subscribed again. Since v0.2.181 the node can renew up to 167 every 30 seconds, closest-to-expiry first. That covers one app's full 500 made at once, or about 2,000 spread over time, if nothing else is due then. Two such apps subscribing at the same moment can still go over, and some leases can expire. There is nothing to configure. If you send telemetry, two new counters show whether your node keeps up: `subscription_leases_lapsed_total` and `subscription_renewals_deferred_total`.

**A stranded-transfer bug is fixed (v0.2.138).** When a large transfer's data
fragments overtook the message describing them — ordinary network reordering —
the two halves could fail to find each other and the transfer was left hanging.
Both orderings are now handled, so a large upload or download no longer strands
itself on a reordered network. This is the same family as the misreporting fixes
above: nothing you did wrong, and nothing you could have seen from the app.

**Apps left open no longer go quiet after half an hour (v0.2.147).** Many apps get live updates through their delegate, the private part of the app that runs on your node. New messages in a chat are one example. Before v0.2.147, your node stopped sending those updates to an open tab 30 minutes after the app last sent a request to its delegate. An app that set itself up once and then only listened would stop showing new activity, even though the tab was still open and connected. Updates came back for another 30 minutes when you reloaded the tab, or when you did something in the app that made it contact its delegate again. Since v0.2.147, your node keeps sending updates to a tab for as long as it stays connected. It stops only when the tab is closed, its connection drops, or the delegate is removed. There is nothing to configure, and you no longer need to reload an idle app to keep it current.

If you run a node that many people reach through a reverse proxy: a single delegate can send live updates to at most 128 connected app tabs at a time. A tab now keeps its place for as long as it stays connected, not just for 30 minutes. A tab that connects when all 128 places are taken still loads and still gets answers to its own requests, but it gets no live updates until another tab disconnects.

**Saves no longer pause for minutes (since v0.2.147).** When an app saves something, such as a message, a post or a settings change, your node first sends a short summary to a nearby peer to see whether it already has that data. If the reply to that check got lost, older nodes waited a timeout that grew with the size of the app's data before they sent the full data. For River rooms that wait was about 1.5 to 2.5 minutes. The save did go through in the end, but the app looked frozen in the meantime. Since v0.2.147 the node stops waiting for a lost reply after a few seconds (at most about 15 with default settings) and sends the full data straight away. You don't need to do anything, and there is nothing to configure. If your node log shows the line "PUT summary-first: probe timed out; falling through to full-state driver", this fallback ran. It is normal and the save still completes. If a save still takes minutes, the cause is something else: work through §7 and §11.

**Publishing no longer waits on a silent peer (since v0.2.181).** Before sending a new contract, your node may ask the next peer whether it already has the contract code. If that peer did not answer within 60 seconds, older nodes kept the upload waiting until a later stall timeout, so the publish looked stuck. Since v0.2.181 the node gives up on that peer after 60 seconds, skips it for this publish, and tries another peer at once. This is not counted as a failure, because the silent peer may have stored the contract anyway. If no other peer works, the publish ends as a timed-out publish did before, and the log shows WARN "PUT code-hash (loopback): hop timed out; ending the originator's attempt". Now and then is harmless. If it appears often, your node may have trouble reaching peers (§7, §11). There is nothing to configure.

**Large website updates are no longer lost after reporting success (since v0.2.174).** When you update an app or website that another peer already holds, your node first checks with that peer and then sends only the change. For a website the change is the whole site, because each publish replaces it. Older nodes sent that change once and never learned whether it arrived. If the connection dropped a large transfer, the publish still reported success, but the network kept the old version. Since v0.2.174, when the change is larger than the streaming threshold and at least half the size of the full data, your node sends the full data the normal way instead. That path notices a dropped transfer, then retries or reports a failure. You upload about the same amount of data as before. There is nothing to configure. The log line "PUT summary-first: outcome" then shows `delta_too_large` with `full_state_followed` set to true. One gap remains: a transfer that stalls without the connection dropping can still end as a local success. If an update does not show up elsewhere, try publishing it again.

**Back and Forward work properly inside apps (since v0.2.172).** Before v0.2.172, if you moved between pages inside one Freenet app and pressed your browser's Back button, the app page went back but the address bar kept showing the later address, and the Forward step was lost. Since v0.2.172, Back and Forward move the page and the address bar together, one step at a time. The address bar now also keeps the page's own `?…` parameters, so reloading it or bookmarking it brings you back to the same page. The node's internal routing and access-token parameters are removed from what the address bar shows. You don't need to change anything. In the rare case that the browser refuses the shell's in-place navigation, the console shows `freenet shell: location.replace on the app frame failed; falling back to iframe.src, Back may step the frame only`, and Back may then step only the app content. Please report it if you see this.

**App pages follow dark mode (since v0.2.181).** In dark mode, mainly in Safari on iPhone and iPad, a dark app could show white browser bars, a white strip under the notch or home bar, or a white area when you scrolled past the edge. The page your node wraps around each app now turns near-black in dark mode, so those areas match the app.

**Apps can stop following a contract (since v0.2.178).** An app on your machine can now tell your node it no longer wants updates for a contract without closing its connection. Before v0.2.178 the node answered such a request with "unsupported contract operation: this node does not support the requested operation type", and the app kept the subscription until it disconnected. Now the node stops sending that app updates for the contract and frees one of the app's subscription slots. Each app connection can hold up to 500 subscriptions. Past that, new ones are refused with an error that contains "per-client subscription limit (500) reached". If nothing else on your node still uses the contract, your node also stops following it on the network, which saves update traffic. There is nothing to configure. Apps built against an older freenet-stdlib simply do not send this request.

**Unresponsive apps are disconnected, and a closed app's subscriptions are released (since v0.2.181).** Your node pings each app on the local API every 30 seconds. Since v0.2.181, if an app has left a ping unanswered for 5 minutes and sent nothing since, the node closes its connection and logs at INFO "Closing a WebSocket connection whose client stopped answering pings". Before, a frozen tab, a crashed tool or a half-dead link could keep its connection, and its subscriptions, forever. Five minutes is enough for a large upload over a slow link. A command-line tool that stops reading replies for more than 5 minutes is also disconnected and must reconnect. Apps that answer pings stay connected. Also since v0.2.181, when an app's connection closes for any reason, the node removes every subscription that app held, including under `freenet local`. You may see INFO "Cleaned up subscriptions for disconnected client". Before, such subscriptions could linger, and each later update logged the ERROR "Failed to send update notification to client (channel closed)". That message is now debug-level only. The deadline is fixed; there is nothing to configure.

### 4.1 When an app asks to run in the background <span class="badge badge-upd">UPDATED</span>

Normally the private half of an app — its delegate — runs only while the app is
open. From **v0.2.138** an app can ask to keep running with **no tab open**: a
shop that answers a buyer while the seller is away, for instance. This is the
first thing your node asks your permission for, so it is worth understanding
before you meet the prompt.

**The prompt comes from Freenet, not from the app.** The node writes it and the
node shows it. An app cannot draw its own version, phrase it more persuasively,
or answer it on your behalf. If you are being asked whether something may run in
the background, that question came from your own node.

**You are asked once, and the answer belongs to the *app*, not to the delegate.**
That distinction is what makes "once" mean once:

- Choosing **Allow** stores the grant. The app shipping a new version of its
  delegate — a routine event — does **not** ask you again.
- What *does* ask again is the app itself being re-keyed, and that also changes
  the app's URL, so a repeat prompt is a visible signal rather than a silent one.
- Choosing **Not now** is remembered too: the app cannot ask again for **seven
  days**. No app can wear you down by asking repeatedly.
- Dismissing the prompt without answering stores nothing, so you will be asked
  next time. Ignoring is not consent — and it is not refusal either.

**Reviewing and revoking.** `/permission/apps`, linked from the dashboard's
*Apps and permissions* card, lists every grant and revokes any of them. Nothing
is permanent because you clicked once.

**Location for apps (since v0.2.178).** Before v0.2.178, a Freenet app could never find out your location, because the browser always refused it. Since v0.2.178, when an app asks for your location, Freenet (not the app) shows a bar at the bottom of the page: "This app wants to know your location." Choose one:

- **Allow while this tab is open**: the app can use your location until you close or reload the tab.
- **Always allow this app**: remembered in this browser until you revoke it. Hosted nodes and custom domains do not offer this option.
- **Deny**: the app gets no location, and you are not asked again for 24 hours (1 hour on hosted nodes and custom domains).

After you allow it, your browser may also ask for location permission for the node's address. Your choices are stored in this browser, not on the node, so a different browser or computer will ask again. To review them, open `/permission/apps` and see the **Location** section. Revoke there stops an app that is using your location at once, and it will ask again next time. Clearing a Deny lets the app ask again. If an app keeps putting the bar up and taking it down without an answer, the page stops asking and the app is told that your position is unavailable. This lasts until you reload the page, until 10 minutes have passed since the app last took the bar down, or until another tab chooses Always allow or clears the Deny. The bar ignores clicks that come too quickly after it appears or while the page is fullscreen. If that happens, a short hint explains why. Click again. There is nothing to configure.

**From v0.2.139 a granted app can also run on a schedule.** Until this release
the permission meant two specific moments: once when the app was installed, and
once each time your node started. A delegate can now also declare *periodic
wake-ups* — "run me every N seconds" — and the node fires them.

The reason this does not need a second question from your node is worth being
precise about, because it is the whole safety argument:

- It is the **same grant**, re-checked at **every** fire. Revoking on
  `/permission/apps` stops the scheduled runs too, immediately and without a
  separate control to find.
- It is the **same budget** described below. Scheduled runs are not an extra
  allowance on top of the background one; they draw from it.
- The schedule is **bounded by the node, not by the app**: no faster than once
  a minute, no slower than weekly, and at most **four** schedules per delegate.
  Only one run per schedule can be pending at a time, so a delegate cannot pile
  up missed fires and then stampede.
- If your node is busy, or the delegate has spent its budget, a fire is
  **deferred rather than run** — and a fire deferred repeatedly is dropped
  instead of queued forever.

Nothing about a pending fire survives a restart; schedules are simply re-armed
when the node starts. So a wake-up missed while your machine was off does not
arrive in a burst when you turn it back on.

**Background work is budgeted.** A delegate running unprompted is limited in how
long it may run and how many contract operations it may perform, per delegate and
across the node as a whole. One that exhausts its budget is refused with a
"retry later" rather than being left to spin — so granting this permission
cannot hand one app your whole node.

**Waiting on your node no longer counts against a delegate's time limit (since v0.2.167).** Each contract or delegate run gets about 5 seconds of its own running time. Before v0.2.167, that 5 seconds also counted time the run spent waiting for your node, for example to read or save a secret or to read a contract's state. On a slow or busy node, a working delegate such as River's could run out of time and fail with a timeout error. Since v0.2.167, time spent waiting for the node has its own allowance of 7.5 seconds. So one run can now take up to about 12.5 seconds in total, up from about 5. A run that is stuck still stops. A run that keeps calling the node in a loop can now use somewhat more of your node's CPU before it is stopped. There is nothing to configure. When a run is stopped, the node usually logs at WARN "WASM execution timed out (epoch deadline exceeded)". The `cause` field says why: `guest_budget` means the code itself ran too long, `host_call_cap` means it spent too long waiting on the node, and `epoch` means the node did not record which limit was hit. A timeout while the code is still starting up logs "WASM execution timed out (epoch deadline exceeded during guest entry)" instead, without these fields. `host_call_ms` and `host_calls` show how much waiting there was. If you often see `host_call_cap`, your node's storage or CPU is probably overloaded.

> **What this permission does not protect you from.** It governs *apps*. It is
> not a barrier against other software already running on your computer: any
> local program that can open a connection to your node can drive a delegate
> regardless of these grants, and could do so before this feature existed. Read
> the permissions page as a record of what you have allowed *apps* to do, not as
> a defense against your own machine. Protecting the machine itself remains the
> machine's own job.

**Only your own machine can remove a delegate (since v0.2.150).** A delegate can now be unregistered only by an app or tool connected to your node from the same machine; a request from anywhere else is refused with "only a local client may unregister a delegate". Unregistering never deletes the delegate's stored secrets.

**Apps sharing a delegate are kept apart (since v0.2.177).** Two web apps on your node can use the same delegate. Before v0.2.177, updates the delegate pushed on its own (contract-change notifications, lifecycle messages, wake-ups) went to every local registration for that delegate. Now an app gets them only when they are for that app: the app made the delegate subscribe, you granted that app background runs, or the delegate was created on its behalf. Command-line tools and other local clients that do not identify as an app still receive everything.

Unregistering changed too. When an app unregisters a delegate, your node removes only that app's registrations and its link to the delegate, and answers success. The delegate stays installed for other apps. To remove the delegate itself, and every app's registrations, unregister it from a local tool that does not identify as an app. Unregistering still never deletes stored secrets. On a hosted node a user's unregister removes only that user's registrations. There is nothing to configure.


**Apps can no longer pretend to be your node when talking to a delegate (since v0.2.155).** An app, or any program connected to your node, may send a delegate only its own app messages. Messages that only your node should send are now refused before the delegate runs. These include contract update notifications, contract read or write results, your answers to the delegate's prompts, messages from other delegates, and start-up or wake-up signals. Message kinds the node does not recognise are refused too. Before v0.2.155 only start-up and wake-up signals were refused. An app could hand a delegate made-up contract state, a made-up answer from you or a made-up message from another delegate, and the delegate could not tell it from the real thing. A refused request returns "a client may send a delegate only ApplicationMessage; <kind> is delivered by the node", where <kind> names the refused message, and the node logs a warning: "Refused a client delegate request carrying an inbound message only the node delivers". There is nothing to configure. If an app starts showing this error after you upgrade, the app is relying on behaviour that is no longer allowed. Report it to the app's author.

**Desktop programs can ask to use an app (since v0.2.156).** A program running on your own computer, such as a desktop client, can ask your node to let it talk to delegates as one particular Freenet app, with that app's data. The program opens a page from your node in your browser, titled "Allow a program to use a Freenet app?". The page shows the app's contract id and the name the program gave itself, and marks that name as unverified. The Allow button becomes clickable after a second and a half. Only allow it if you just started that program and asked it to connect; otherwise choose Deny. A request you do not answer expires after 10 minutes.

If you allow it, the program keeps a token and can reconnect after restarts without asking again. Every such grant is listed under "Programs using an app" on `/permission/apps`, where Revoke cuts the program off at once and closes any open connection. Your node holds at most 64 of these grants; once it is full, new requests are refused with a message asking you to revoke one on the Apps and permissions page.

These requests are accepted only from the same machine. Changing `--ws-api-address`, `allowed-host` or `allowed-source-cidrs` does not let another computer ask, and requests through a reverse proxy that adds forwarding headers are refused. A node in hosted mode does not offer them. As with background permission, approval does not protect you from malicious software already running as your user, which could open and answer the page itself.

**Browser extensions can ask to use an app too (since v0.2.180).** A browser extension can now ask your node for the same kind of grant as a desktop program. The extension shows you the same "Allow a program to use a Freenet app?" page. The page names the extension by its browser address, for example `chrome-extension://abcdefghijklmnopabcdefghijklmnop` or `moz-extension://<id>`. If the extension gave itself a name, the page shows that too, marked as not verified by Freenet. Only allow it if you just asked that extension to connect. To find an extension's address, look it up on your browser's extensions page.

The grant works only for that one extension. Another web page cannot use it, and neither can a desktop program. Extension grants are listed on `/permission/apps` as "The browser extension &lt;address&gt;", and you can revoke them there. They count toward the same limit of 64 grants as desktop programs. One extension can have at most two requests waiting for you at a time.

The same restrictions apply as for desktop programs: requests are accepted only from this machine, never through a reverse proxy that adds forwarding headers, and never on a hosted node. A refused connection gets an HTTP 403 error. Your node checks the address the browser reports, so ordinary web pages cannot pretend to be an extension. It does not stop one extension that can rewrite request headers from claiming another extension's address. That extension would still need the other one's token. Install only extensions you trust. There is nothing to configure.

**Firefox extensions (since v0.2.181).** In v0.2.180 a Firefox extension's approval page did not open. The browser showed an HTTP 403 page saying "open this page directly from the program that asked". Firefox reports a tab an extension opens as a load from another site, and the node refused it. Since v0.2.181 the node accepts such a load, but only for a live request a browser extension made. Desktop programs are not affected. There is nothing to configure. Every refused load now reads "open this page directly from the program that asked; if the request has expired, start again there". If you see it, the request may have expired: ask the extension to connect again. Do not open an approval link that a web page or a message gave you.

**Limits on what contracts and delegates hand back (since v0.2.157).** Error and log messages from a contract or delegate are cut to 1 KiB before your node logs them or passes them to an app, ending with a note such as "... [truncated, N bytes total]". One delegate run may produce at most 4096 messages and 128 MiB of output, and one request to a delegate at most 256 MiB in total; a result over these is rejected as a delegate error. Your node also checks every memory location a contract returns against that contract's own memory: a bad one fails only that operation, with an error including `WASM module returned an invalid memory reference: ...`, where before a buggy or malicious contract could read or write outside its sandbox or panic and crash the node. If you keep seeing that error for one contract, the contract is broken; tell its app's author. Delegate results are not checked this way yet (#6217). Nothing to configure.

**Faster delegate replies on a busy node (since v0.2.157).** A request to a delegate that is not already busy now starts at once, instead of queueing behind all the node's contract work (where a 1 ms request could wait seconds). Requests to a busy delegate, registrations and removals still go through the main queue. The new queue holds 128 requests, the last 16 kept for apps on your own machine (hosted-mode users count as remote). When it is full a request is refused at once with an error, and the node logs "Refused a delegate request: the delegate lane is full" (or "Refused a non-local delegate request: the delegate lane's intake is full apart from its local reserve") on the first refusal and each time the total doubles. Seeing these often means something is sending far more delegate requests than usual.

**Faster delegates; larger virtual memory figure (since v0.2.175).** On 64-bit machines your node now reserves a large block of address space for each delegate. This lets delegate code skip many memory checks, so it runs faster. The reservation is 4 GiB plus small guard areas. It is only reserved, not used. Real memory use (RES/RSS) does not go up, and a delegate still cannot use more than 256 MiB. What you will notice is a much larger virtual size (VIRT in `top`, VSZ in `ps`), often several GiB more than before. This is expected and is not a memory leak. On 64-bit Windows and macOS it is always on. On Linux, BSD and other Unix systems (including Android, illumos and Solaris), the node turns it on only if its address-space limit (`ulimit -v`, or `LimitAS=` in a systemd unit) is unlimited or at least 64 GiB. With a lower limit, on 32-bit systems, or on OpenBSD, delegates keep the old 256 MiB setup. If the node cannot read the limit, it logs `getrlimit(RLIMIT_AS) failed; keeping 256 MiB delegate memory reservation`. There is nothing to configure.

**Less memory held after loading contracts (since v0.2.179).** Your node compiles each contract's and delegate's WebAssembly to machine code when it loads it, unless a cached copy is on disk. Before v0.2.179 the compiler kept its working memory until the node stopped. On one test node with about 130 contracts that was roughly 150-170 MiB of resident memory that was never released. Now the node frees it as soon as each module is ready, so nodes hosting many contracts should use less memory. There is nothing to configure.

**A flood of relayed requests can no longer crowd out your own apps (since v0.2.161).** Your node's contract work now arrives in separate queues by priority. Requests from apps on your own machine get a queue of 2,048. Requests your node relays for other peers get 1,024. Background upkeep, such as renewals, interest sync and placement caching, gets 256. Disconnects and contract evictions are never refused. When a queue is full, a new request is refused at once instead of waiting behind everything else. Your node also limits how many relayed GET, PUT, SUBSCRIBE and UPDATE requests it handles at once: at most 256 from any one address (an IPv4 address or an IPv6 /64) and 4,096 in total. Your own apps' requests do not count toward these limits. A relayed request over a limit is refused straight away. A GET is answered "not found", so the requester asks its next peer. A PUT is answered "PUT relay: peer overloaded, try another", and the node that started the PUT retries through a different first peer instead of failing. A refused UPDATE is repaired later, the same way as a rate-limited one. Since v0.2.168 these limits also cover relayed subscriptions, unsubscribes, and the small "is the contract already here?" checks that another node sends before a PUT. Before v0.2.168 a single peer could get past the limits by sending these instead. A refused SUBSCRIBE is answered "not found", so the requester asks its next peer. A refused pre-PUT check is answered "not held here", so the node sending the PUT sends the full contract state instead. Refused unsubscribes and follow-up probe messages are dropped without a reply. These limit refusals are logged only at debug level. The node logs "Refused a contract-handler event: its admission lane is full" on the first queue refusal and each time the total doubles. For relayed or background work this is logged at INFO and is normal under heavy load. For your own apps it is a WARN, and the app gets an error at once. If you see that warning often, an app on your machine is sending more than 2,048 requests at a time. There is nothing to configure.

**A save whose first peer never got it is retried, or reported honestly (since v0.2.168).** When an app saves something, your node hands the data to a first peer. Sometimes that peer never receives it: the send cannot go out, or the connection drops before the peer answers. Older nodes could spend their retries on that dead peer. If the send could not go out at all, they sometimes told the app the save had succeeded when only your node held the data. Since v0.2.168 your node treats such an attempt as undelivered. It tries a different first peer, and the failed try does not use up one of its normal retries. For ordinary (non-chunked) saves, the node will move on to a new first peer this way at most 3 times. A peer that timed out is also skipped on the next try. A timeout alone does not give an extra try, because the peer may have stored the data. A large upload sent in chunks now shares one time budget of at most 10 minutes across all its tries; before, each try could take up to 10 minutes. If no reachable peer is left, the app now gets an error: "PUT was stored locally on this node but could not be propagated to any reachable peer (a re-PUT of the same version will be rejected as not newer)". The data is safe on your node, but nobody else has it yet. Re-saving the same version will be refused as not newer. Let the app save a newer change once your node has peers again (check §7). There is nothing to configure.

**Chunked uploads that fail part-way are retried (since v0.2.173).** A large upload is sent in chunks. The connection to the first peer can stay up while your node gives up sending the chunks, or never hears that they arrived. Before v0.2.173 your node did not notice, and the app could be told the save succeeded when only your node held the data. Now your node waits for the chunked send's outcome, within the same 10-minute budget. If the send was given up or never confirmed, it logs a WARN "PUT relay (loopback): the transport gave up the payload stream to the first hop; ending the attempt as undelivered ..." and tries a different first peer. The peer may in fact hold the data in the unconfirmed case. If no other peer is left, it asks the same peer once more, if that peer is still connected. If that fails too, the app gets the "PUT was stored locally on this node but could not be propagated to any reachable peer" error described above. A send that is only slow on your own uplink is not a failure. If no outcome arrives in time, the attempt waits for a reply or the stall timeout, as before. There is nothing to configure.

**Large downloads that break partway are retried through another peer (since v0.2.176).** A large contract or website reaches your node as a stream of pieces. Before v0.2.176, if that stream was cut partway after your node had used its normal three routing attempts, the download failed. The app showed an error, or the page did not load. Since v0.2.176 your node asks the network again. While other routes exist, it avoids the peer whose stream failed. One download can recover this way up to two times, so it makes at most three streamed attempts in total. Each recovery raises the routing attempts allowed to at least three more than used so far. A request pinned to a single peer, or one that has run out of time, still fails as before. There is nothing to configure. If a large app sometimes fails to load, reload it. If it fails every time, check your network connection and your bandwidth settings.

**Fewer failed saves when part of the path drops out (since v0.2.168).** A PUT (publishing or saving contract data) passes from peer to peer, and peers along the way may keep a copy. Before v0.2.168, suppose a peer had stored the copy and then could not reach the next peer: the send failed, that peer disconnected, or no reply came before the operation timeout. The PUT was then usually reported as failed, often only after the full timeout, even though the data was already stored on the network. Since v0.2.168 a peer that stored the copy reports the PUT as successful in that case, and also when the next peer answers "peer overloaded". A real rejection from further along, such as an invalid state, is still normally passed back to the app as an error. A peer that did not store a copy still passes the failure back. Nothing to configure.

**Uploads that depend on other contracts (since v0.2.169).** Some contracts can only be checked against the state of another, "related" contract. Since v0.2.169, when an app on your node uploads such a contract, your node looks up the related contract in its own store. If it is not there, your node fetches it from the network itself. It no longer trusts a copy supplied with the request. Fetches started by your own apps get reserved capacity. Fetches caused by other peers, or with no known source, are capped, so peers cannot make your node fetch without limit. If another peer relays such an upload through your node and the related contract is missing, your node passes the upload on without storing a copy. There is nothing to configure. At info level you may sometimes see "related-fetch decision count" log lines. They are routine and are logged only when a count reaches a power of two.

**Contracts and delegates cannot reach each other's records (since v0.2.161).** When a contract or delegate calls into your node, the node now works out which one is calling from the call itself. It no longer trusts an id the contract or delegate passes in. Before this, a buggy or malicious contract could pass another running instance's id and read or change that instance's memory or input/output records. Contracts and delegates that behave correctly see no difference. Nothing to configure.

**If you run a node for other people with `--hosted-mode`** (env `FREENET_HOSTED_MODE`, config `hosted-mode`, off by default), since v0.2.150:

- The node refuses any client-API connection without a user token (`userToken`), answering HTTP 403 "this hosted Freenet node requires a user token (userToken) on the client API". Older clients that left the token out used to land in the node's shared space and now cannot connect.
- Each delegate runs as the user who asked for it; a delegate it calls also runs as that user and sees only that user's secrets.
- The node never runs a delegate on its own: no contract-change notifications, start-up runs or periodic wake-ups. A delegate can still subscribe to a contract, which keeps it up to date for the user's own reads.
- Unregistering removes only that user's registrations. To remove the delegate itself, restart without hosted mode and unregister it locally.
- Imports into the node-local (shared) secret scope are refused.
- Permission prompts require a user token, and each user sees only their own.

**What visitors to a hosted node see (since v0.2.156).** Every app on a hosted node has a bar above it that the app cannot hide. It now reads "Stored encrypted on this server. Install Freenet for full privacy." Before v0.2.156 it read "Hosted proxy, not private. Your data is stored on this server." and gave no way forward. "Freenet" in the bar links to https://freenet.org/, and "Install Freenet" links to https://freenet.org/quickstart/. The Account menu's "Your own peer" section and the hint shown after "Move to my peer" also link to the quickstart, so a visitor with no peer of their own knows where to get one. These links open in a new tab and leave the hosted session where it was. There is nothing to configure, and nodes without hosted mode show no bar.

**Per-user operation limits on a hosted node.** In hosted mode, each connection that presents a user token (`userToken`) may send contract operations, delegate operations and node queries at a sustained 10 per second (`--per-user-op-rate-limit`, env `PER_USER_OP_RATE_LIMIT`, config `per-user-op-rate-limit`; `0` turns the limit off). Each user starts with a burst allowance of up to 500 operations, which refills at the sustained rate (`--per-user-op-burst`, env `PER_USER_OP_BURST`, config `per-user-op-burst`). Connections without a user token, and nodes not in hosted mode, are never limited. Before v0.2.163 the burst default was 100. That was too low: one River page load sends about 135 operations in its first second or so, so some were refused and the app could sit stalled for about 10 seconds. Since v0.2.163 a refusal names what it refused, for example "operation rate limit exceeded for contract <id>; retry shortly" or "operation rate limit exceeded for delegate <key>; retry shortly", so the app knows which request to retry. Requests with no single target, such as node queries, get "operation rate limit exceeded; retry shortly". At debug log level the node logs "Rejecting operation: per-user operation rate limit exceeded". If you set `per-user-op-burst` to a low value yourself, consider raising it so app start-up bursts are not refused.

**Tracked-user and token caps (since v0.2.170).** A hosted node tracks separate allowances for at most 100,000 user tokens, for operations and for exports. Past that cap, with no idle users to drop, new users share one overflow allowance using the same rate and burst settings. The node warns once per run ("per-user op-rate map at cap ..." or "per-user export-rate map at cap ..."). Normal use never gets close, so this warning usually means someone is sending made-up tokens. The node also keeps at most 10,000 app sign-in tokens and drops the least recently used ("origin_contracts reached capacity; ..."). A long-idle app tab may then need a reload. A contract `validate_state` or `update_state` result more than 1 MiB over the maximum state size is refused with "exceeds limit".

**Serving apps on custom domains (since v0.2.172).** A hosted node can serve a Freenet web app at a domain someone else owns, such as `https://www.example.com/`, instead of at `https://<your host>/v1/contract/web/<id>/`. The feature is off unless you list one or more target hostnames: `--custom-domain-target web.example.org` (repeatable; env `FREENET_CUSTOM_DOMAIN_TARGET`, which takes one value; config `custom-domain-targets = ["web.example.org"]`, a top-level key). It works only together with `hosted-mode = true`. If you set targets without hosted mode, the node logs "Custom domains DISABLED: custom-domain-targets requires hosted mode" and leaves the feature off. When it starts, it logs a WARN line, "Custom domains ENABLED: ...". The first target is your public origin. Links to other apps go there, and the verification page tells domain owners to point their domain at it. Add it with `--allowed-host` too, or the node logs "the first custom-domain-target is not an allowed host" and your own pages refuse requests for it.

A domain owner publishes a CNAME (or matching A/AAAA records) to one of your targets, plus a TXT record `_freenet.<their host>` containing `contract=<contract id>`. The node checks both in DNS and caches the answer for the records' TTL (30 seconds to 1 hour). Owners can test their setup at `https://<your host>/v1/hosted/domains`. If your public site uses a path allowlist, add `/v1/hosted/domains*` to it. You need a TLS front end that issues certificates on demand. With Caddy, use `on_demand_tls { ask http://127.0.0.1:<ws-api port>/v1/hosted/custom-domains/authorize }` and a catch-all `https://` site that sets `X-Freenet-Custom-Domain-Site: 1`. Your own site blocks must strip that header. The authorize endpoint answers only loopback requests that carry no forwarding headers, so do not expose it publicly. The full Caddyfile is in docs/custom-domains.md. The node approves at most 30 new certificate names an hour, and at most 5 of them can come through an ordinary wildcard DNS record. It records approved names in `custom-domain-certificates.txt` in its secrets directory.

When upgrading: with custom domains on, a request that carries a forwarding header (`X-Forwarded-*`, `Forwarded`, `X-Real-IP`) and has a `Host` of `localhost` or an IP address is refused with HTTP 421. A reverse proxy must pass the browser's `Host` through unchanged. Nodes without `custom-domain-targets` are not affected.

**Per-domain limits and a clearer hosted bar (since v0.2.181).** The node now limits each registered domain (per the public suffix list), so one domain owner cannot use up what all domains share. Each registered domain gets at most 5 new certificate names an hour and 30 certificate (`ask`) lookups a minute for names not yet approved. It can have at most 2 `ask` lookups, 4 serving lookups and 2 verification-page checks running at once. Until a name has served a request, its certificate approvals are also capped each hour: 10 per name and, after each name's first approval, 30 per registered domain and 60 in total. Once a name has served a request, these approval caps no longer apply, so its renewals are not capped by them. The node records this as a `served <name>` line in `custom-domain-certificates.txt`. Do not remove those lines. If a new domain owner reports that their certificate is not issued yet, the hourly limits may be full: wait up to an hour and try again.

On a custom domain, the hosted bar now names the hostname ("You are on &lt;host&gt;.") and warns that whoever controls that host can read the visitor's access key. Its Account menu there has no "Restore from key" or "New ID". "Copy key", "Move to my peer" and "Export data" remain. Hostnames listed in `identity-handoff-origins` count as your own and keep the full menu.

**Capping how many people use a hosted node at once (since v0.2.172).** On a node in hosted mode you can limit how many users are active at the same time with `--hosted-max-active-users N` (env `HOSTED_MAX_ACTIVE_USERS`, config `hosted-max-active-users`). A user counts as active while they have a client-API connection open, and an idle open tab counts. The default is `0`, which means no limit. The setting has no effect on a node that is not in hosted mode.

When N users are active, a new visitor who opens an app gets a small page headed "This server is busy right now" instead of the app. The node answers with HTTP 503 and `Retry-After: 120`. The page links to the Freenet install page and has an "Open this app on my computer" button, which opens the same app on the visitor's own peer at `http://127.0.0.1:7509/...`. People already connected keep working. A visitor who already loaded the app, for example by reloading or moving between pages in it, can still connect until there are N + N/4 connections (at least N + 1). Past that, a new user's connection is closed with code 4401 and the page reloads onto the busy page.

One client address may hold at most N/20 of the slots, and at least 4. IPv6 addresses are grouped by /56. This keeps one client from filling the cap with made-up tokens. Behind a reverse proxy, the node learns each visitor's address only from an `X-Freenet-Client-IP` header that the proxy sets on every request, and it trusts that header only from loopback. The proxy must replace any value the client sent. In Caddy use `header_up X-Freenet-Client-IP {client_ip}`, and in nginx use `proxy_set_header X-Freenet-Client-IP $remote_addr;`. Without the header, the per-address limit is off and the node logs once at WARN "Hosted active-user cap: a connection arrived without a client address ...". If a CDN sits in front of your proxy, set the proxy to take the real client address from it. Otherwise all visitors share the CDN's few addresses, and the per-address limit will turn people away long before the cap. The same can happen to many users behind one campus or mobile-carrier address.

While the node is turning people away, it logs at INFO "Hosted active-user cap: refusing visitors. ..." at intervals rather than on every refusal. The line shows `active_users`, `max_users`, `refused_pages_total` and `refused_connections_total`. The `*_by_source_total` fields count refusals caused by the per-address limit. If those climb while `active_users` is well below `max_users`, check your proxy's client-address setup. The cap is one pool for everything the node serves, custom domains included. On a custom domain, a reload is not yet recognised as a returning visitor, so a reload there can land on the busy page.

A node that does not use hosted mode behaves as before, apart from the local-only unregister rule.

**Background runs can now call other delegates (since v0.2.164).** When a delegate with background permission runs with no tab open, for example on a scheduled wake-up or when a contract it follows changes, it can now send messages to other delegates on your node. Before v0.2.164 the node dropped those messages without telling anyone, so a background app that relied on a helper delegate, such as a shared identity or key manager, simply didn't work while you were away.

This means one grant reaches further than one app. If you allow app A to run in the background, A's delegate can start any other delegate on your node by messaging it, including the delegate of an app you never allowed to run in the background. Your node does not referee between delegates. The delegate that receives the message is told which delegate sent it (the node vouches for this), and it decides for itself whether to act. Grant background permission only to apps you trust.

The node still sets the limits:
- A single background run can try to message other delegates at most **16** times. Any messages after that are refused and logged.
- The time spent on those calls comes out of the calling app's background budget, not the other delegate's.
- The other delegate's reply is discarded during a background run. It does not reach the calling delegate or any tab.
- A delegate cannot message itself.
- Hosted nodes do not start background runs at all.

There is nothing to configure. To stop this, revoke the app's grant on `/permission/apps`. If your log shows a line starting "Dropped an inter-delegate message", the node skipped one message. Usually this is because the other delegate was busy or unavailable at that moment. It is not a sign that something is broken.

### 4.2 Opening `freenet:` links <span class="badge badge-upd">UPDATED</span>

From **v0.2.140**, a Freenet app can be shared as a link. The *Open in Freenet*
button on <https://freenet.org/open> produces one of the form
`freenet:<contract-id>…`, and clicking it opens that app **in your browser,
through your own node** — the same `http://127.0.0.1:7509/…` address you would
reach from the dashboard.

**It is set up for you.** `freenet service install` registers the link handler
(so do the install script, the Windows setup wizard and `freenet service
doctor`). An install that predates this release is caught up the first time the
updated node starts — but only where the node is launched the standard way: the
Linux user service, the Linux `--system` service for the user named in its unit
(since v0.2.175), or the Windows startup entry. The node never registers the
handler while running as root. For anything else, run
`freenet service url-handler register` once. How it is registered depends on the platform:

| Platform | Registration |
|---|---|
| Linux | A desktop entry in `~/.local/share/applications/`. It becomes the default handler **only if no other handler is already set** — a choice you made is never replaced. |
| Windows | A per-user registry entry (`HKCU`), so no administrator rights are needed. |
| macOS | Declared by the `Freenet.app` bundle itself, which is launched if it isn't running. A bare binary outside the app bundle cannot receive links on macOS. |

To opt out, run `freenet service url-handler unregister`. That removes the
registration **and** stops the node re-adding it on start. `freenet service
url-handler register` puts it back. Installs without the service (Nix,
`cargo install`, a hand-run binary) use `register` to opt in.

**System installs on a desktop (since v0.2.175).** Before v0.2.175, a `--system` install never registered `freenet:` links. Now, when you run `install.sh` with sudo on a machine that has `xdg-open`, it registers the handler for the user who ran sudo, not for root. If that user earlier ran `freenet service url-handler unregister`, that choice is kept. `sudo freenet uninstall` and `sudo freenet service uninstall --system` remove that user's handler. They read the user from the `User=` line in `/etc/systemd/system/freenet.service` and never touch `/root`.

**What a link can and cannot do.** Any website can fire a `freenet:` link at
your computer, so the handler treats every link as hostile:

- A link can only choose **which contract** to open. The scheme, host and port
  come from your own node's config, not from the link, so a link cannot send
  your browser anywhere else.
- The link is passed to the browser as a single argument after a literal `--`,
  never through a shell, so it cannot smuggle in extra options.
- The handler **never starts a stopped node** (that would fight with the service
  supervisor). If your node isn't running you get a local page saying so,
  rather than a silent failure.
  On macOS, opening the link launches `Freenet.app` exactly as a double-click
  would.

**Which address a link opens (since v0.2.181).** The link handler reads `ws-api-address` (default `::1`) and `ws-api-port` (default `7509`) from your node's `config.toml`. It opens the link only after something answers Freenet's `/v1/version` on that address. `0.0.0.0` and `::` are treated as `127.0.0.1` and `[::1]`. If the same node also answers on `127.0.0.1`, checked by the node's instance id (the new `x-freenet-instance` header on `/v1/version`), the browser opens `http://127.0.0.1:7509/…`. Before v0.2.181 the handler always used `127.0.0.1` and ignored `ws-api-address`. If another program held `127.0.0.1:7509`, such as an `ssh -L` tunnel, the link went to it or said Freenet was not running. A node set to a specific address also showed as "not running". Now another program on `127.0.0.1` is not used in place of your node, because its instance id does not match. If you set `ws-api-address` to a LAN address, links use it only while this machine still holds that address. An app opened at `http://[::1]:7509/…` works in Chrome and Firefox but not Safari. Use `http://127.0.0.1:7509/` there.

**Node in Docker, links on the host.** The host still needs Freenet installed to register the link handler. Since v0.2.181 the handler tries `[::1]` by default, and the usual Docker port mapping does not publish it. Add `ws-api-address = "127.0.0.1"` to the host's Freenet `config.toml` (create the file if it is missing).

Links that were shared earlier in the `freenet://…` form still work.
`freenet.org/open` now emits the form without `//`, because some desktops (KDE
among them) lowercase what they take to be a host name, and in the `//` form
that is the contract id, which is case-sensitive.

**If your node is still connecting.** Right after the node starts, it needs a moment to join the network. If you open an app link during that time, you see a *Connecting to Freenet...* page. Since **v0.2.145**, that page stays on the app's address and tries again every few seconds for up to two minutes. The app opens by itself once the node has joined, with the link exactly as it was shared, including any parameters and `#…` part. Earlier versions sent you to the dashboard after three seconds, so you lost the link and had to open it again. If the node still hasn't connected after two minutes, you are taken to the dashboard, where you can check its status. While the page waits, your address bar may briefly show an extra `_freload=…` parameter. Freenet uses it to limit how long the retries run. It is removed once the app loads, and the app never sees it. (Retrying needs JavaScript. With JavaScript turned off, you still go to the dashboard.)

**If your node can't reach the network (since v0.2.181).** With no connections at all (internet down, a firewall, or no gateway answering), an app link shows the *Connecting to Freenet...* page above. Before v0.2.181 the node searched until it gave up, then showed a "not found" / *Loading contract…* page, as if the app did not exist. Now it can stop early, after searching for at least about 15 seconds. It stops only when every gateway dial made since your request has failed and none is still running. Gateways waiting to retry are not counted. When in doubt the node keeps searching, so a node that is just slow to connect keeps trying. The page is sent as HTTP 503 with `Retry-After: 60` and `Cache-Control: no-store`. Apps on the WebSocket API get a "not connected" error, not "not found". The log shows INFO "GET client: this node is not connected to any peer or gateway; returning a not-connected error to client" and "not connected; cannot get contract `<id>`: ...". Earlier versions logged an ERROR, "error getting contract". If you see these, check your network and run the health check (§7). Once the node connects to any peer, requests search normally again. There is nothing to configure.

**Live updates right after startup.** An app you open while your node is still joining the network follows its contracts through the gateway your node first connected to. That gateway can answer your node, but it can't pass on later changes to it. Before **v0.2.146**, such an app could load normally and then show no new messages or changes for several minutes (up to about six), until the node's regular renewal happened. Since **v0.2.146**, your node remembers which subscriptions it made this way. As soon as it has a proper connection to the network, it renews them through that connection. If that doesn't work, it tries again every two minutes until it does. There is nothing to configure. If an app opened right after a restart seems frozen, wait a minute or two before you reload it.

**Updates spread sooner after a subscribe (since v0.2.180).** Sometimes another peer subscribes to a contract through your node, and your node answers from a copy it already has. Often that copy is only left over from an upload your node passed along, and your node is not linked to the rest of the network for that contract. Before v0.2.180 your node did not make that link until its regular renewal, about six minutes later. Until then, changes the subscribing peer made reached only that peer and your node. Since v0.2.180 your node makes the link right away, either toward the contract's home on the network or toward a closer node that also holds it. It skips this when it is already linked or is the contract's home node. Your node limits how often it does this, both per peer and in total, so a peer that subscribes to many contracts cannot make it send a burst of extra requests. Over the limit, the link waits for the regular renewal as before. There is nothing to configure, and nothing is logged above debug level.

**Cached pages open while the node is still joining (since v0.2.173).** If your node already has a complete stored copy of a contract, a web app opened through `http://127.0.0.1:7509/` gets that copy right away, even before the node has joined the network. The log shows INFO "Serving locally cached contract state before network join". Before v0.2.173 this worked only for plain lookups, and a page that also asked to follow the contract failed until the join finished. Contracts your node has never stored, or stored without the code a request asks for, still wait for the join.

<div class="page-break"></div>

# Part III — Operating Your Node

## 5. The Service: Day-to-Day Control <span class="badge badge-upd">UPDATED</span>

All service management goes through `freenet service …`. On Linux these commands
drive systemd (user service by default; add `--system` everywhere if you
installed system-wide); on macOS, launchd; on Windows, the tray wrapper.

| Command | What it does |
|---|---|
| `freenet service status` | Health summary: is the service installed, running, which binary/version, key paths. **Start here whenever something feels off.** |
| `freenet service start` / `stop` / `restart` | Start, stop, or bounce the node. |
| `freenet service logs` | Follow the node's log output live. |
| `freenet service logs --err` | Only error-level logs. |
| `freenet service disable` | Keep the node stopped **persistently** — it will not come back on reboot or re-login until you re-enable. (The supervisor stays installed; only the node idles.) |
| `freenet service enable` | Undo `disable` and start the node again immediately. |
| `freenet service doctor` | Repair a wedged install (see §11.3). |
| `freenet service report` | Generate a diagnostic report and upload it after you confirm (see §10). |
| `freenet service install` / `uninstall` | Add or remove the service itself. |

**Stopping vs disabling:** `stop` is temporary — the service starts again on the
next boot. `disable` writes a persistent marker that makes the node refuse to
run until you `enable` it again. Use `disable` when you want Freenet off for a
while on a laptop, for example.

**`freenet service disable` works on Windows (since v0.2.181).** Before v0.2.181, on Windows, `freenet service disable` wrote its marker to the Roaming folder (`%APPDATA%\The Freenet Project Inc\Freenet\config`). The node reads its config from the Local folder (`%LOCALAPPDATA%\The Freenet Project Inc\Freenet\config`), so it never saw the marker and kept running. `freenet set-telemetry-preference` had the same problem: an answer saved there never took effect. Since v0.2.181 these commands use the node's Local folder. If an older version left a marker behind, `freenet service status` prints "Note: an older version wrote a disable marker to ..., where the node never looked, so the daemon is NOT disabled. `freenet service enable` removes it; run `freenet service disable` again if you meant to disable it." `freenet service enable` deletes the stale marker and prints "Removed a disable marker an older version left at ... (it had no effect)." A telemetry answer in the old location is ignored, so the installer asks again. Also since v0.2.181, `freenet service stop` and `disable` work when run from PowerShell 7. Before, their process listing failed there, so they stopped nothing and the old node kept running. Linux and macOS were not affected.

**`service disable --system` really keeps a system node off (since v0.2.181, Linux).** On system-wide installs, `sudo freenet service disable --system` used to write its marker into root's config directory. The node runs under the service account and looks in its own config directory, so it never saw it. The command only restarted the node, which came back after the next reboot. `enable --system` and `status --system` checked the same wrong place. Since v0.2.181 these three commands use the service account's config directory and write the marker as that account. If you ran `disable --system` on an older version and the node still runs, run it again after upgrading. If your unit file may point the node at a different config directory, the command stops and asks you to name it: `sudo freenet --config-dir <DIR> service disable --system`. That directory must hold the node's config file (`config.toml`). If you run `disable` or `enable` without `sudo`, you get "the system service runs as another account (uid N), so this needs root; try:" followed by the command to run.

> **Stopping the node on purpose is no longer mistaken for a crash** (v0.2.135).
> The supervisor counts crashes to decide whether a freshly updated version
> should be rolled back (§13). A deliberate `freenet service stop` — or a
> `systemctl stop` — used to be counted the same as a crash, so stopping your
> node a few times shortly after an update could trip the crash-loop detector
> and revert a version that was working perfectly. Deliberate stops are now
> recognized as deliberate.

> **A restart no longer costs you delegate subscriptions** (v0.2.137). A bounce
> used to leave every delegate — the part of an app that holds your private
> data — unsubscribed from the contracts it had been following, which is why
> some apps needed reopening after a restart. Those subscriptions are now
> restored from disk; §4 covers the brief warm-up and the two ceilings.

## 6. Configuration

### 6.1 Where things live (Linux)

| What | Default location |
|---|---|
| Config directory | `~/.config/freenet/` |
| Data directory (contract state, databases, caches) | `~/.local/share/freenet/` |
| Logs | under the data/log dir shown by `freenet service status` |
| Gateway cache | `gateways.toml` in the config directory |
| Secrets (encrypted delegate keys) | `secrets/` under the data directory |

Override with `--config-dir`, `--data-dir`, `--log-dir` flags or the
`CONFIG_DIR`, `DATA_DIR`, `LOG_DIR` environment variables. See Appendix B for
macOS/Windows paths.

> **Your config file is `config.toml` — exactly that name** (v0.2.135). The node
> used to scan the config directory and could pick up a near-miss such as
> `config.bak.toml` or `config.old.toml` instead of the real file, silently
> running on settings you thought you had retired. It now loads `config.toml`
> directly when it exists and does not scan the directory at all. Keeping backup
> copies alongside your live config is safe again — but if you have been relying
> on a differently named file being found, rename it to `config.toml`.

**`config.toml` holds only the settings you chose (since v0.2.175).** Before v0.2.175 the node rewrote `config.toml` on every start with every setting in it, defaults included. A saved default then looked like your own choice, so when a later release changed that default, your node kept the old value. Since v0.2.175 the file starts with `config-format = 3`. The node writes a setting only if you set it in the file, or passed it as a flag or environment variable with a value different from the default, or if the file cannot be read without it. It also keeps a few values it worked out itself: the data and secrets paths, and the network port it picked at random on first start. Every missing setting uses the default of the release that is running.

On the first start of v0.2.175 or later, an older `config.toml` (one without `config-format`, as every earlier release wrote it) is cleaned up. Every key whose value equals today's default is removed, and the node keeps running with that same value. This also removes a value you typed yourself if it happens to equal today's default. Your node then follows that default if a future release changes it. To pin such a value, put it back in `config.toml` (the file is now format 3, so it stays), or pass it as a flag. A saved `network-port` is always kept. If you roll back to a release older than v0.2.175, that release writes all defaults again and drops `config-format`. After you upgrade back, the cleanup runs again. If the file cannot be read with those keys removed, the node keeps them and logs a warning: "config.toml did not parse with its default-valued settings removed, so they were read as set and the rewritten file keeps them; a later release's new default does not reach them until they are deleted". To clear it, delete those keys yourself.

**`freenet local` has its own config file (since v0.2.177).** Before v0.2.177, `freenet local` and your installed service (`freenet network`) shared `config.toml` and `gateways.toml`. The node saves its settings on every start, so a test run such as `freenet local --ws-api-port 7510` saved that port, and `mode = "local"`, into the service's file. The service then moved to that port or into local mode on its next start. Since v0.2.177, `freenet local` keeps its own `config.toml` and `gateways.toml` in a `local/` folder inside the config directory (`~/.config/freenet/local/` on Linux), and never writes the service's files.

On its first run, `freenet local` copies its starting settings from the shared `config.toml`, except `telemetry-enabled`. After that it reads and writes only `local/config.toml`, and ignores later edits to the shared file, with one exception: `telemetry-enabled = false` in the shared file still turns telemetry off for local runs. If the shared file changed after the local one was written, the log says so at INFO, in a line beginning "the shared config file changed after freenet local's own file was written". To change a local setting, edit `local/config.toml` or pass the flag. Running `freenet` with no subcommand uses local mode when only `local/config.toml` exists, unless that file says `mode = "network"`. `freenet service report` reads the service's `config.toml`. It uses `local/config.toml` only when there is no service file, or when the service file is a `mode = "local"` file left behind by an older `freenet local` run.

If an older `freenet local` already moved your service to another port or into local mode, upgrading does not undo it. Fix the `mode` and `ws-api-port` lines in the shared `config.toml` by hand, then restart the service.

### 6.2 Options you're most likely to touch <span class="badge badge-upd">UPDATED</span>

Every option can be given as a CLI flag or an environment variable:

| Option | Default | Meaning |
|---|---|---|
| `--ws-api-port` | `7509` | Local WebSocket API + dashboard port. |
| `--network-port` | `31337` | UDP port for peer-to-peer traffic. |
| `--address` | `::` (dual-stack) | Bind address for the network listener. |
| `--log-level` (`LOG_LEVEL`) | `info` | `error`, `warn`, `info`, `debug`, `trace`. |
| `--max-hosting-storage` | follows the disk budget (since v0.2.173) | Optional cap on contract state kept on disk. If you leave it unset, state may use the disk budget minus what WASM code and the compile cache take, with a 16 MiB floor. The disk budget is the smaller of `--hosting-disk-pct` (default 0.5) of the disk space available to Freenet (Freenet's own usage plus free space on the data-dir mount) and `--max-hosting-disk` (default 5 GiB on a desktop peer, 32 GiB on a gateway or hosted-mode server, since v0.2.175). Set this only to hold state below that. Before v0.2.173 the default was RAM ÷ 8, clamped 128 MiB–1 GiB (§17). |
| `--hosting-mem-share` (`HOSTING_MEM_SHARE`) | ignored since v0.2.173 | Deprecated and hidden. Hosting RAM is always one eighth of the machine's RAM or cgroup / `MemoryMax` limit (never the desktop 512 MiB limit), at least 64 MiB. A value other than the default makes the node log a WARN at startup: "--hosting-mem-share is deprecated and ignored (#6636); resident hosting memory ceiling is sized automatically at 1/8 of the host/cgroup memory limit". Remove it from your config and service files; it will be removed in a later release. |
| `--max-blocking-threads` | 2×CPU (4–32) | Threads for blocking work such as WASM execution. Since v0.2.172 an ordinary peer also runs at most 4 async worker threads (§17). |
| `--telemetry-enabled[=true\|false]` (`FREENET_TELEMETRY_ENABLED`) | `false` (since v0.2.178) | Sends your node's public IP address and port, public key, peer connections, contract keys, OS/architecture, version and operation timings to the public dashboard at telemetry.freenet.org. Contract content is never included. See the notes below. |
| `--telemetry-endpoint` (`FREENET_TELEMETRY_ENDPOINT`) | `https://telemetry.freenet.org` (since v0.2.178) | Where that telemetry goes. |
| `--otel-telemetry-enabled` (`FREENET_OTEL_TELEMETRY_ENABLED`) | `false` | Export **your own** node's metrics to **your own** OpenTelemetry collector (§19). Entirely separate from `--telemetry-enabled`. |
| `FREENET_ROUTING_HIERARCHICAL` | *(obsolete)* | **No effect since v0.2.142.** The hierarchical estimator always routes, and the older routing stack this switch used to select has been removed, so there is no longer a way back to it. A node that still sets the variable logs a warning saying so. Remove it from your environment or unit file. |
| `FREENET_ROUTING_LOSS_PRICING` | on | Set to `0`, `false`, `no` or `off` to make routing ignore measured packet loss and stop preferring lossy connections when dropping one (since v0.2.174). Loss is still measured and reported. While it is off, the node logs a startup warning that begins "FREENET_ROUTING_LOSS_PRICING is set off: routing ignores measured packet loss". An empty value counts as unset. Any other value leaves the feature on and logs a warning. Use it only as an emergency switch. |

> **Don't reach for `FREENET_ROUTING_FALLBACK_ISOTONIC` as a replacement.** It
> sounds like the old switch's successor, but it is an *emergency* fallback that
> routes on a configuration no release has ever shipped as a whole — not the old
> router. The node warns at startup while it is on. Leave it unset unless a
> developer asks you to set it for a specific problem.

> **The project telemetry endpoint moved in v0.2.134**, from
> `nova.locut.us:4318` to `telemetry.freenet.org:4318` — a role-based name, so
> the address survives future host moves. You do not need to do anything: the
> node stores the resolved endpoint in `config.toml`, and on the first start
> after upgrading it recognizes the old default and re-derives the new one. An
> endpoint you set yourself, by flag, environment variable, or by hand in the
> file, is left alone. Since v0.2.178 the default is `https://telemetry.freenet.org`
> (see the next note).

**Telemetry is off by default and goes over HTTPS (since v0.2.178).** Before v0.2.178, telemetry was on unless you turned it off, and it went over plain HTTP to `http://telemetry.freenet.org:4318`. Since v0.2.178 it is off unless you turn it on, and when it is on it goes to `https://telemetry.freenet.org`.

Upgrading turns telemetry off for most existing nodes. Older releases wrote `telemetry-enabled = true` into every `config.toml`, whether or not you chose it. Since v0.2.178 that line counts as unset, so telemetry goes off. If you answered yes to the installer's telemetry question, your file also holds `telemetry-prompted = true` and telemetry stays on. An old plain-HTTP endpoint (`http://telemetry.freenet.org:4318` or `http://nova.locut.us:4318`) in a file written by an older release also counts as unset, so the node moves to HTTPS. A plain-HTTP endpoint you set on v0.2.178 or later is kept.

At startup the log says either "Telemetry reporting is off. Turn it on with --telemetry-enabled, FREENET_TELEMETRY_ENABLED=true, or in the node dashboard." or "Telemetry reporting enabled (turn off with --telemetry-enabled=false, FREENET_TELEMETRY_ENABLED=false, or in the node dashboard)".

You can turn telemetry on in three ways:

- **Installer.** `install.sh` and `install.ps1` ask "Share node telemetry? [y/N]". The answer defaults to no, and you are asked only once. Set `FREENET_TELEMETRY_ENABLED=true` or `false` to answer without the question.
- **Dashboard.** The dashboard has a **Node telemetry** card with Off and On buttons. Until you choose, it also shows a one-time prompt, "Telemetry is now off by default…", with *Share telemetry* and *Keep off*. Your choice is saved to `config.toml`, but it takes effect only after you restart Freenet: the card says "Restart Freenet to start sending telemetry" (or "…to stop sending telemetry"). If a command-line flag or `FREENET_TELEMETRY_ENABLED` sets telemetry, the card says so, because that setting overrides `config.toml` at startup. A hosted node does not offer these controls.
- **Flag or environment variable.** Use `--telemetry-enabled` or `FREENET_TELEMETRY_ENABLED=true`, as before.

If you run your own `telemetry-endpoint` receiver, nothing changes for you.

**Telemetry uploads are compressed (since v0.2.168).** With `telemetry-enabled` on, the node now gzip-compresses each batch it sends to the telemetry endpoint and sends it with the header `Content-Encoding: gzip`, so uploads use much less bandwidth. The node also no longer sends two kinds of event the project's collector was already throwing away: `ignored` and `transfer_started`. These are now dropped on the node before they are queued, so they no longer count against the node's telemetry rate limit and cannot crowd out events that matter. The dashboard shows the same data as before, and there is nothing to configure. If you set `telemetry-endpoint` to a receiver of your own, it must accept gzip-encoded OTLP/HTTP JSON. The standard OpenTelemetry Collector does. This change does not affect your own OpenTelemetry export (`otel-telemetry-enabled`).

**Telemetry names your node by its public address once known (since v0.2.169).** With `telemetry-enabled` on (off by default since v0.2.178), the telemetry events your node sends to the project dashboard are labelled with your node's peer id: its public key plus an address. Before v0.2.169, some recurring events built that label once at startup: the per-minute message-mix rollups, the RTT and reference-ping reports, and the join-version report. On an ordinary (non-gateway) node the label then held the listening address, usually `0.0.0.0:<port>`, for the whole run. Since v0.2.169 these events read the label each time they are sent. They use the external address your node has learned, as its other telemetry events already did, and if that address changes the label follows. Events sent before the node learns its address still show the listening address. This includes the one-time startup events `auto_update_state` and `quic_breaker_start`. Contract content is never included. There is nothing to configure. To send none of this, set `telemetry-enabled = false`.

**Large QUIC transfers are reported in more detail (since v0.2.173).** With `telemetry-enabled` on, a QUIC transfer of 256 KiB or more is now reported as `transfer_completed_large` instead of `transfer_completed`, with extra figures about that hop from your side (round-trip times; on the sending side congestion, loss and bandwidth-limit holds; flow-control block counts on both sides). A failed one stays `transfer_failed`, now with the same figures and `fell_back_to_udp`. Contract content is never included; if you run your own `telemetry-endpoint` receiver, expect the new event name.

**`connect_connected` now means a real connection (since v0.2.175).** With `telemetry-enabled` on, your node sends `connect_connected` once for each new connection it adds to its ring. Before v0.2.175 it sent one whenever a CONNECT response arrived, which was before your node had even dialed that peer. Expect fewer `connect_connected` events, and a lower `connect_accepts_emitted` figure in the router snapshot. Your node does not make fewer connections: the old figure also counted attempts. On these events `latency_ms` and `initiated_by` are now empty. If you chart these figures from your own `telemetry-endpoint` receiver, expect a step down at the upgrade.

**GET lost-route waits are counted (since v0.2.176).** With `telemetry-enabled` on, the `router_snapshot` event carries four more running totals. A local GET can stop because the peer it was routed through dropped off, and the node then waits for that peer to come back. The totals count waits started (`get_lost_route_waits_started_total`), peer came back (`get_lost_route_wait_peer_back_total`), peer did not (`get_lost_route_wait_not_back_total`), and GET succeeded after a wait (`get_lost_route_wait_success_total`). They contain no addresses and no contract content. If you run your own receiver, treat these fields as optional, because older nodes do not send them.

**Telemetry can be turned off with the flag (since v0.2.177).** `--telemetry-enabled=false` turns project telemetry off, and `--telemetry-enabled` alone turns it on. Write the value with `=`; `--telemetry-enabled false` does not work. The flag works before or after the subcommand, so `freenet --telemetry-enabled=false network` works too. Before v0.2.177 the flag took no value, so `=false` was rejected, and `telemetry-enabled = false` in `config.toml` always won, even over the flag or `FREENET_TELEMETRY_ENABLED=true`. Now the order is: command line or environment for that run, then the config file, then the default (off by default since v0.2.178). Turning telemetry off with the flag or environment variable is saved to `config.toml`. Turning it on that way applies only to that run and never replaces `telemetry-enabled = false` in the file. If you also run v0.2.176 or older, use `FREENET_TELEMETRY_ENABLED=false` or `telemetry-enabled = false`, which every release accepts.

**Telemetry fixes and new fields (since v0.2.177).** These only matter if telemetry is on or you run your own `telemetry-endpoint` receiver.

- `transport-snapshot-interval-secs` (`--transport-snapshot-interval-secs`, `FREENET_TRANSPORT_SNAPSHOT_INTERVAL_SECS`, default 30) set to `0` now turns off only the `transport_snapshot` events. Before, `0` or a very large value could crash the telemetry sender when a tick ran late, and then no telemetry was sent until restart. Values from 1 to 9 are raised to 10, and values above 86400 are lowered to 86400, each with a warning. A harmless INFO line "transfer event channel closed (a newer telemetry reporter took the global sender); ..." replaces a busy loop that used 100% CPU.
- `router_snapshot` carries `connect_rejected_received_total` (CONNECT rejections received from relays), `connect_rejected_while_isolated_total` (those received while your node had no ring connections) and `transient_gateway_connections`. The two totals reset to 0 on restart. `transient_gateway_connections` above 0 while `ring_connections` is 0 means your node reaches a gateway but has not joined the ring. No addresses or reasons are included. Treat these fields as optional in your receiver.
- `elapsed_ms` on the event ending a GET, on `put_success`, and on a SUBSCRIBE time-out now shows the real duration. Before, operations over 10 to 20 minutes reported 0. Subscribe success and not-found events still measure only the last attempt. Long-tail latency figures may rise a little after the upgrade.


**Capping your node's upload (since v0.2.148).** If you set `total-bandwidth-limit` (in bytes per second, in `config.toml` or as `--total-bandwidth-limit`), it is now a true limit on everything your node sends: app data, handshakes, acknowledgements, keepalives and resends, across all connections together. Before v0.2.148 it only set the speed for each connection, so the node as a whole could send more than you asked for, especially with many peers or a high `min-bandwidth-per-connection`. Now `min-bandwidth-per-connection` is a floor inside the total. It never takes you over the limit, and if you set it higher than the total it is lowered to match. The limit holds on average, so short bursts can go over it. The **Data Transfer** chart's upload rate should settle at or below your limit. A value of 0 means no limit (since v0.2.156): there is no node-wide cap and no per-connection share, and `bandwidth-limit` applies if you set it. Since v0.2.172, leaving it unset no longer means no limit on an ordinary peer (see the 1 MB/s default below). Before v0.2.156, a total of 0 still held each UDP connection to about 1 MB/s and made the node ignore `bandwidth-limit`. When the limit is on, the log says so at startup (`Node-wide egress cap active ...`). It also warns you if the limit is too low for the number of connections your node allows. Since v0.2.169 you can also set this limit from the dashboard (§3).

**Legacy UDP tuning settings are being retired (warning since v0.2.163).** Five settings only tune the older UDP transport: `min-bandwidth-per-connection`, `streaming-threshold`, `ledbat-min-ssthresh`, `congestion-control` and `bbr-startup-rate`. If your `config.toml` or command line changes any of them from its default, your node logs one warning at startup that lists them: "These settings tune the legacy UDP transport, which a future release removes. After that release they are accepted and ignored, so you can delete them from your config." `min-bandwidth-per-connection` and `bbr-startup-rate` have no default, so giving either one any value triggers the warning. The other three trigger it only when their value differs from the default: `streaming-threshold` 65536 bytes, `ledbat-min-ssthresh` 102400 bytes (100 KB), and `congestion-control` `fixedrate` (in any capitalisation). For now these settings still work exactly as before, and a node that leaves them at their defaults sees no warning. Once the legacy UDP transport is removed, these keys and flags will still be accepted, so your config file and service unit keep working, but they will have no effect. You can delete them at any time. Where this manual suggests raising `min-bandwidth-per-connection`, bear in mind that this setting is going away.

**Transfers on a busy connection take turns (since v0.2.149).** Under `total-bandwidth-limit`, each connection now sends its transfers' pieces in turn instead of in random order, so the transfers on a connection move forward at the same pace; before, an unlucky transfer could wait more than 5 seconds for its next piece and fail partway through. With N transfers on a connection that gets C bytes per second, each sends a 1,200-byte piece about every N × 1200 / C seconds, so about 5 × C / 1200 transfers fit at once (roughly 80 at 20 KB/s). If a transfer's next piece would have to wait past the 5-second limit, the node refuses it at once instead of letting it stall: the transfer fails with "next fragment refused: its connection's queue would reach the egress deadline", and its operation retries as it normally does. If this happens often, raise `min-bandwidth-per-connection` or `total-bandwidth-limit`. Since v0.2.156 the node-wide limit is shared in turn too. Before, transfers waiting for it grabbed room in random order, the experimental QUIC path won most of it, and an unlucky transfer could wait past the 5-second limit and fail. Now every waiting transfer and QUIC connection queues in one line and is served roughly in arrival order, with the same N × 1200 / C spacing as above, counting every waiting sender on the node. Connections are not isolated from each other: a peer that runs many transfers through your node gets a correspondingly larger share of the limit.

**Resends under a limit are held to half of it (since v0.2.157).** With `total-bandwidth-limit` above 0, a resend of a lost packet goes out only while resends have used less than half the limit over the last second and it would not put the node more than 100 ms of sending into debt; otherwise it keeps its place and is retried at least 2 ms later, and a tail-loss probe (a speculative early resend) that does not fit is skipped. Before v0.2.157 resends always went out at once, which on a lossy link could put the node far over its limit and stall transfers while it paid the debt off. A connection whose resends are still refused one retransmission timeout after the first refusal sends them anyway, so lost packets are still given up on after the usual number of tries. In `transport_snapshot` telemetry, `egress_retransmits_deferred`, `egress_probes_skipped` and `egress_retransmits_uncapped` / `egress_retransmits_uncapped_bytes` count this; steady non-zero `uncapped` figures mean the limit is too low for your connections' losses, so raise `total-bandwidth-limit` or lower `max-number-of-connections`.

**Peers are capped at 1 MB/s by default (since v0.2.172).** If you run an ordinary peer and set neither `total-bandwidth-limit` nor a non-zero `bandwidth-limit`, your node now caps everything it uploads at 1,000,000 bytes per second (1 MB/s), across all connections. This is the same as the dashboard's **Home** preset, which now shows as selected on such a node. Before v0.2.172, leaving the setting unset meant no node-wide cap, so a node with many peers could fill your upload. Gateways and nodes started with `--hosted-mode` are not affected and stay uncapped unless you set a limit. If you set `bandwidth-limit` to a value above 0, the default cap is not applied and `bandwidth-limit` works as before. To remove the cap, set `total-bandwidth-limit = 0` (or `--total-bandwidth-limit 0`), or choose **Unlimited** on the dashboard. The log then says at INFO level (it was a warning before v0.2.172): `total-bandwidth-limit is 0 (unlimited): no node-wide egress cap and no per-connection share is applied, and bandwidth-limit applies if set`. Since v0.2.172, choosing **Unlimited** on the dashboard writes `total_bandwidth_limit = 0` to `config.toml` instead of deleting the key, so it survives a restart. Any limit you save from the dashboard also deletes a `bandwidth_limit` / `bandwidth-limit` line from `config.toml`. If uploads seem slower after upgrading and you never set a limit, the cause is probably the new default. Raise the limit or set it to 0.

**Large updates on a slow upload are no longer sent twice (since v0.2.156).** When your node sends a large contract state to a subscriber, it waits for the transfer to finish before marking the subscriber as up to date. Before v0.2.156 it waited only 2 minutes. On a slow or lossy upload, or under a low `total-bandwidth-limit`, a large state could take longer (a 31 MiB state needs about 270 KB/s to finish in 2 minutes), so the node treated the send as failed and sent the whole state again on the next update. Now the wait grows with the size of the transfer: at least about 4.5 minutes, and about 15 minutes for a 31 MiB state, just under how long the receiving peer keeps a slow incoming transfer open. The limit on how many large transfers your node starts at once is unchanged. There is nothing to configure.

**Transfers stall or fail after setting a limit.** A limit that is too low for the number of transfers running at once now makes those transfers slow down and can make some of them fail, where older versions would just have sent more than the limit. The log names the cause, at most once a minute. *"too many concurrent streams for the node-wide cap: raise total-bandwidth-limit"* means the total is too small. *"... raise min-bandwidth-per-connection or total-bandwidth-limit"* means a single connection's share is too small. Raise the setting it names, or remove the limit.

**Per-connection speed (`bandwidth-limit`, works since v0.2.152).** Each connection to a peer is paced at about 1.25 MB/s (1,250,000 bytes per second), the rate of the default `fixedrate` congestion controller. Since v0.2.172 an ordinary peer with no bandwidth options set also has the 1 MB/s node-wide default above. On a gateway, a hosted node, or a node with `total-bandwidth-limit = 0`, there is no node-wide limit, so with many peers the node can send that rate times the number of connections. *(Older help text and docs gave this default as 3 MB/s or 10 MB/s; those figures were wrong, and the behaviour has not changed.)* `bandwidth-limit` (bytes per second, in `config.toml` or as `--bandwidth-limit`) caps each connection separately. Before v0.2.152 it only set a connection's starting speed and was replaced almost at once, so it had no real effect; now it holds for the life of the connection. It can only slow a connection down, never speed it up, so 10 peers can still receive up to 10 times the figure. Short messages, acknowledgements and resends are not limited by it. When `total-bandwidth-limit` is set to a value above 0, `bandwidth-limit` is ignored (the log says `bandwidth-limit is ignored because total-bandwidth-limit is set`); use the total to limit what your node sends as a whole. Since v0.2.172, setting `bandwidth-limit` above 0 also turns off the 1 MB/s node-wide default. A value of 0 is ignored, with the warning `bandwidth-limit = 0 is ignored (unset); use total-bandwidth-limit = 0 to disable the node-wide cap`. A value below 65,536 (64 KiB/s) is raised to 65,536 with a warning beginning `bandwidth-limit is too low for long transfers to complete; raised to the minimum`. If you set a low `bandwidth-limit` in the past, large transfers will be slower after upgrading and very large ones, such as multi-megabyte contract states, can time out; raise or remove the value if that happens.

**QUIC obeys your bandwidth settings (since v0.2.156).** If your node runs QUIC (`shadow` or `prefer`, below), each QUIC path is now limited to the same speed as its UDP connection: `bandwidth-limit`, or the connection's share of `total-bandwidth-limit`, and data sent over QUIC counts against the node-wide total. Before v0.2.156 QUIC paths ignored both settings and could send many times the limit to nearby peers. There is nothing new to configure. Two caveats: once data is sent over QUIC, a peer whose traffic is split between UDP and QUIC can get up to twice its per-connection share, though `total-bandwidth-limit` still caps the node as a whole; and control messages and one-packet messages are not held to the per-connection limit, the same as on UDP. Since v0.2.158 a default node also sends data over QUIC (see the data ramp below), so both caveats apply to it.

**Experimental QUIC switches (since v0.2.149; unset means `prefer` on every platform since v0.2.160).** `transport-quic` (`--transport-quic`, `FREENET_TRANSPORT_QUIC`) takes `off`, `shadow` or `prefer`. Since v0.2.160, leaving it unset means `prefer` on every platform. From v0.2.157 to v0.2.159 it meant `prefer` on Linux, macOS and Windows and `off` on other platforms such as FreeBSD (in v0.2.155 and v0.2.156 it meant `shadow` on Linux and macOS and `off` on Windows). If you build Freenet yourself for another platform and set nothing, since v0.2.160 your node runs QUIC like a Linux node. To keep it as it was, set `transport-quic = "off"`, or `quic-data-percent = 0` to keep only the data on UDP. With `shadow` or `prefer` the node opens a QUIC endpoint on its existing peer port (31337/UDP by default, so no firewall change) and upgrades connections to peers that also run QUIC to a QUIC path. With `shadow` that path carries control messages only and all application data goes over the normal UDP transport. With `prefer` a pair of peers sends its data on the QUIC path only when both nodes run `prefer` and both offer data, and falls back to UDP if the path cannot be used. Each node makes its offer with `quic-data-percent` (`FREENET_QUIC_DATA_PERCENT`, 0–100), which fixes your node's share; `quic-data-percent = 100` offers data to every peer. Without it the node follows the release's ramp (since v0.2.158, below); before v0.2.158 the share was 0 and a stock node sent no application data over QUIC.

**QUIC carries data by default (since v0.2.158).** v0.2.158 started the release's QUIC data ramp at 2026-11-16 02:30 UTC, and v0.2.159 keeps it unchanged (an emergency stop was added and reverted within v0.2.159, so no release stops the ramp). The ramp runs on that UTC clock, not on when you installed the release. If you set neither `transport-quic` nor `quic-data-percent`, a node in `prefer` (the unset default on every platform since v0.2.160) sends application data over QUIC to a growing share of its peer pairs: 5% for the first 6 hours, rising gradually to 25% at 12 hours and to all pairs at 24 hours (from 2026-11-17 02:30 UTC). A node whose clock reads earlier than the start uses 5%. A pair moves only when both sides run v0.2.158 or later and both offer data; every other pair keeps its data on UDP. When a pair's data turns on, its QUIC path is closed and reopened once; this is not a fault and needs no restart. At startup the node logs `transport-quic = "prefer" negotiates data with this share of pairs`, and as the share grows it logs `QUIC data: this node offers data to this share of its pairs` at INFO. A node that never set `transport-quic` or `quic-data-percent` follows the ramp without asking, because the unset default is worked out each time the config is read and is never written to `config.toml`. A value you pass once with `--transport-quic` or `FREENET_TRANSPORT_QUIC` is saved to `config.toml` and stays until you remove it there. Since v0.2.175 this applies only if the value differs from the default. Because a stock node now sends data over QUIC, QUIC memory counts toward its connection limit and a crash-breaker trip moves its data back to UDP for a cooldown (both below).

**A silent QUIC path is kept up to 120 seconds (since v0.2.159).** If a peer goes silent on a QUIC path that carries data, new data moves to the normal UDP connection after about 10–15 seconds, so nothing new is lost. Before v0.2.159 the node also closed the QUIC path after about 70 seconds of silence, and one-packet messages still waiting for an acknowledgement on it were lost. Since v0.2.159 a path that still has its UDP connection stays open: if the peer is heard again within 120 seconds those messages are delivered; if not, the path ends at 120 seconds. A busy path can still close earlier, about 15–25 seconds into an outage, if its sends stop moving. A QUIC-only path with no UDP connection still closes at about 70 seconds. There is nothing to configure. With telemetry on, QUIC path closes your node makes itself are now reported as `liveness_tx` or `closed_tx` instead of `reset`.

**The stalled-path warning names the peer (since v0.2.177).** When a busy QUIC path is closed because its sends keep timing out with nothing acknowledged, the WARN "QUIC path: sends keep timing out and nothing is acknowledged; closing the path, ..." now also shows `remote=` (the peer's address) and `age_secs=` (seconds since the path was built). A small `age_secs` means the path never worked; a large one means it stopped working. The same `remote=` again and again points at one peer or route; many different ones point at your own network. Note that the peer's address now appears in your log at WARN.


**A lookup waits for a host that went quiet (since v0.2.175).** When an app asks for a contract, your node sends the request to a first peer. If that peer goes silent and your node closes the connection, the peer might be the contract's only host, briefly unreachable. Over QUIC this close can come about 30–40 seconds into the silence. Before v0.2.175 the request then went to other peers whose connections to that host were closing too. Each answered "not found", and the app could be told the contract does not exist. Since v0.2.175 your node remembers a first peer cut off for silence. Once its normal retries are used up, it waits once for that peer to reconnect and asks it again. This happens only for silence. A peer that closed the connection itself, or that your node dropped, ends the attempt as before. The retries and this wait together end within 4 minutes, the same limit as before. A streamed reply that arrives after that is assembled under its own time limits. So a failing lookup can take longer than before. Lookups your node makes for its own internal work do not wait. There is nothing to configure.

**Connections start on QUIC, including gateway joins (since v0.2.167).** Until v0.2.163, every peer connection was first set up over UDP and only then upgraded to a QUIC path. From v0.2.164 to v0.2.166, about a quarter of eligible peer pairs set up their connection directly over QUIC. Since v0.2.167, every pair of peers that both run `transport-quic = "prefer"` (the unset default) and both have their QUIC endpoint up sets up its connection directly over QUIC. The pairs are picked by a fixed hash of the two peers' keys, and this choice is separate from the data ramp. The node that accepts the connection decides, using the lower of the two releases' shares. So a pair where one side runs v0.2.164 to v0.2.166 stays at about a quarter, and a pair where either side runs an older release keeps the old setup. If a direct QUIC setup fails, only that connection falls back to the normal UDP setup, so the connection still forms. Since v0.2.168 the node never stops trying direct QUIC because of failures. From v0.2.164 to v0.2.167, a node that saw this with 3 different peers stopped direct QUIC connects for 6 hours and logged at INFO "QUIC-native connects off after native failures with distinct peers" (or, for connections it accepts, "QUIC-native decisions off as acceptor after native failures with distinct joiners"). Neither message appears since v0.2.168, and the telemetry fields `connect_native_demotions` and `connect_native_acceptor_demotions` are always 0. If your QUIC path is broken, connects still form, but each one waits for the QUIC attempt to fail first. To stop direct QUIC setups, set `transport-quic = "shadow"` or `"off"`. Joining through a gateway can now start on QUIC too: a joining node on v0.2.167 or later tries QUIC first when the gateway index marks that gateway as native, and falls back to UDP if that fails. In v0.2.167 to v0.2.170, any failed QUIC join stopped the node from trying QUIC with that gateway for 10 minutes. Since v0.2.171, with UDP fallback on (the default), the 10-minute pause starts only if the UDP join that follows succeeds, which shows that QUIC was the problem. If the UDP join fails too, the gateway itself is probably unreachable, so no pause is set, any existing pause is cleared, and the next attempt tries QUIC again at once. If you run a gateway: since v0.2.167, a gateway on `prefer` accepts direct QUIC joins from nodes it has not seen before, whether or not it is listed in the index. A gateway on `transport-quic = "shadow"` or `"off"` does not accept them, and setting one of those is the only way to turn this off. Since v0.2.171, a peer that rejoins from an address that already has a connection to your gateway keeps that connection's normal share of incoming traffic. Before, its packets were counted against the smaller allowance for new joiners and could be dropped. There is no setting for the share. A node on `"shadow"` or `"off"` never sets up connections this way. With telemetry on, the node reports how its direct QUIC setups ended (`connect_native_setup_*`), with no peer address.

**Routing avoids lossy links (since v0.2.174).** Your node now measures packet loss on each connection and uses it when choosing where to send a request. A link is penalised only when its loss is more than twice your node's typical loss (the median across its links). Before v0.2.174 routing ignored loss, so a peer that kept losing packets was used as often as a clean one. When the node drops or swaps a connection for its normal maintenance reasons, it now drops one that has been lossy for a while first. Loss alone never makes it replace a connection. If most of your links are lossy, the node treats the problem as your own connection and singles out no peer. There is nothing to configure; the emergency switch is `FREENET_ROUTING_LOSS_PRICING` (§6.2). With `--telemetry-enabled`, the `link_loss_*` fields report what it measured and decided, for example `link_loss_baseline_ppm`, `link_loss_persistently_lossy_links`, `link_loss_changed_picks_total` and `link_loss_victims_total`. An occasional INFO line "Link-quality table full: dropped the peers longest without a sample, then least measured" is harmless.

**A late failed connection attempt no longer drops a working peer (since v0.2.174).** If an extra attempt to reach a peer, such as UDP hole punching, failed after the node had already connected to that peer another way, older nodes stopped routing through the peer, showed a failure on the dashboard and delayed redialling the address. Now that failed attempt is ignored while a connection to the address is up. The log still shows "Outbound connection failed"; if the peer is still connected, you can ignore it.

**Direct QUIC joins are throttled after a gateway restart (since v0.2.171).** After a gateway starts, it limits how many new nodes can join per second: 5 a second for the first 30 seconds, then 20 a second until 2 minutes have passed, then no limit. UDP joins always had this limit. Since v0.2.171 direct QUIC joins have their own limit at the same rates, counted from when the QUIC endpoint starts. The two limits are separate, so a gateway can take up to 10 joins a second across both paths (then 40). A QUIC join over the limit is silently dropped, and the joining node treats it like any other failed QUIC join. By default it then joins over UDP and pauses QUIC with that gateway for 10 minutes. So for the first 10 minutes or so after a gateway restart, expect more joins to arrive over UDP. This is normal and fixes itself. There is nothing to configure. With metrics on, these drops are counted as the `throttled_ramp` gateway-admission outcome.

**Gateways limit work on UDP join packets (since v0.2.175).** A gateway does expensive cryptography for every UDP join packet it accepts. It now limits that work for the whole gateway, not per address:

- Packets too short to be a real join request are dropped without decryption.
- The gateway decrypts at most 400 join packets a second in total, with a burst of 100.
- An address (an IPv4 address, or an IPv6 /64) that caused 32 decrypts within 10 seconds gets lower priority. It still gets through while the gateway has spare capacity. When it does not, the address is held to about one decrypt a second, still subject to the restart ramp.
- At most 1024 joins can be in progress at once. When that is full, the oldest unfinished join is dropped.
- During the restart ramp above, one address can take at most half of each window's slots, but always at least one. So during a restart an address can be refused for the rest of a window.

Before v0.2.175 the gateway allowed one join decryption per second per IP address. That slowed honest peers joining from behind the same NAT and did little against a flood from many addresses. The one-per-second limit now applies, per IP and port, only to a peer reconnecting after a restart and to addresses recently refused for an incompatible version. None of these limits can be configured, and there is no new log message. With `telemetry-enabled` on, the node reports how often each limit applied: `gw_intro_bucket_drops`, `gw_intro_demotion_denials`, `gw_handshake_evictions`, `gw_ramp_window_full_refusals`, `gw_ramp_group_share_refusals`, `gw_ramp_refusals_after_decrypt` and `gw_intro_no_session_key`. If you do not run a gateway, nothing changes for you.

**Fewer lost messages on direct QUIC connections (since v0.2.165).** On a connection that started directly over QUIC, a message sometimes has to wait for the other peer to allow another stream. Before v0.2.165, if that wait passed its deadline (1 s for a small message, 2 s for a large message or a stream), the node dropped the message, because such a connection has no UDP fallback. Since v0.2.165 the node tries the same connection up to two more times and drops the message only after about 3 s (small message) or 6 s (large message or stream). Nothing reached the other peer on a failed attempt, so a retry cannot deliver a message twice. There is nothing to configure. With telemetry on, `not_opened_retried` and `not_opened_retry_sent` count the retries and the messages they saved. `native_short_queue_full` counts messages refused because the connection's send queue was already full.

**Peer traffic is compressed (since v0.2.169).** Your node now uses zstd to compress larger messages and QUIC streams it sends to other peers. It does this only when the peer at the other end reports v0.2.169 or later. Traffic to older peers, or to peers whose version is unknown, is sent uncompressed as before, so mixed-version networks keep working. Only messages of 1,200 bytes or more are tried. The compressed form is used only if it is at least 64 bytes smaller and at least 5% smaller than the original. Data that does not shrink, such as media that is already compressed, goes out unchanged. Bandwidth use should drop as more of your peers upgrade. There is nothing to configure and no switch to turn it off. The receiving node limits how far compressed data can expand and how much compressed data it holds per stream, so a peer cannot exhaust your memory with a small "zip bomb" message. Such a stream is dropped. If the log shows the warning "QUIC path: failed to initialize zstd stream decoder", that one QUIC stream was dropped. The connection itself carries on.

**Duplicate-packet memory is capped per connection (since v0.2.176).** For each connection, your node remembers the ids of recent packets so it can acknowledge a resent packet without handling it twice. Before v0.2.176 the only limit was age (60 seconds), so a peer sending very fast could make this list grow without bound. Now each connection keeps at most 57,344 ids, about 4.6 MiB. At the cap the oldest ids are dropped; new packets are still acknowledged. The first time a connection hits the cap, the node logs at INFO "received packet tracker reached its cap (expected under sustained load); evicting oldest entries" with the peer's address. After that, every 65,536 ids dropped on that connection, it logs "received packet tracker at its cap; evicting oldest duplicate-detection entries" with the cap and the total dropped (no address). These lines are normal on a busy connection. Rarely, a short message resent after its id was dropped is handled a second time. There is nothing to configure.

**Unfinished operations no longer pile up in memory (since v0.2.179).** Before v0.2.179 the node kept a record of every operation it had sent to a peer that never finished (for example a cancelled request) until that peer disconnected, so a long-running node's memory grew slowly. Now a record is dropped once no new message has been sent for it in 10 minutes. There is nothing to configure; at `debug` level the node logs "Swept live transactions past their retention".

**QUIC connections use post-quantum key exchange (since v0.2.172).** When your node sets up a QUIC path, it now offers the hybrid key exchange X25519MLKEM768 first. This pairs the post-quantum ML-KEM-768 with the classical X25519, so traffic recorded today cannot be decrypted later by an attacker who breaks only one of the two. This covers QUIC upgrades of UDP connections, direct QUIC connections and direct QUIC gateway joins. Two peers use it only when both run v0.2.172 or later. With an older peer the handshake falls back to plain X25519 at once, with no extra round trip, so mixed-version networks keep working. The handshake messages are about 1.2 KB larger, which adds a few packets to each new QUIC connection. Connections on the normal UDP transport are not affected. There is nothing to configure and no new log message. The hybrid exchange has no switch of its own: the only way to avoid it is to turn QUIC off altogether.

To keep your data on UDP, set `quic-data-percent = 0` (or `transport-quic = "shadow"`); either also keeps your full connection limit. To turn QUIC off entirely, set `transport-quic = "off"`; since v0.2.157 that is deprecated and logs `transport-quic = "off" is deprecated: QUIC is to replace the UDP transport, and a later release will not offer a way to turn it off`, so plan for it to go away. An unknown or misspelled value is treated as `off` and logs "Unknown transport-quic value; QUIC stays off" (no deprecation warning). If the endpoint cannot be created, the node logs a warning and runs with QUIC off. With telemetry on, the node also reports its QUIC endpoint state (`up`, `off_config`, `off_platform`, `off_breaker`, `off_bind`, `off_abort`, `died` or `unknown`) to the same central endpoint, with no peer address. `quic-max-paths` (`--quic-max-paths`, `FREENET_QUIC_MAX_PATHS`, enforced since v0.2.156) caps how many QUIC paths the node holds at once, counting paths being offered or dialed. It defaults to `max-number-of-connections`, a larger value is lowered to that, `0` turns QUIC upgrades and (since v0.2.171) QUIC-native connections off, and a value that is not a whole number is ignored with a warning.

**Native QUIC connections count toward `quic-max-paths` (since v0.2.171).** A QUIC-native connection now takes a slot from the same `quic-max-paths` limit as upgraded paths and gateway joiners. Before, a native connection could open whenever `transport-quic` was `prefer`, even with `quic-max-paths = 0`, while the crash breaker was keeping QUIC off, or when the path limit was full. Now a node uses native QUIC only when `transport-quic` is `prefer`, `quic-max-paths` is above 0, the crash breaker is not keeping QUIC off, and a path slot is free. There is nothing new to configure.

**Loss filter trial on QUIC connections (`quic-floor-gate-percent`, since v0.2.177).** Some home links drop a small share of packets at random, even when idle. Standard congestion control treats every loss as congestion and slows large transfers sharply on such links. Since v0.2.177, up to about 10% of your node's QUIC connections run a filter called FloorGate. It measures the loss the path has while its queue is empty and does not count that much loss as congestion. The rest keep the existing filter. Connections are picked from your node's key and the peer's address, and a node-wide limit caps how many run it at once, so 10% is a ceiling, not a promise. FloorGate runs only while your node may send data on QUIC (`transport-quic = "prefer"` and a data share above 0). Set the share with `quic-floor-gate-percent` (`--quic-floor-gate-percent`, `FREENET_QUIC_FLOOR_GATE_PERCENT`): a whole number from 0 to 100, default 10. `0` turns it off. Any other value, such as `off`, `-1` or `100%`, also turns it off and logs once "quic-floor-gate-percent is not a whole number from 0 to 100; FloorGate is off". With telemetry on, a QUIC transfer report on a FloorGate connection includes `floor_p0_ppm`, the measured random-loss floor in parts per million.


**Busy gateways no longer stall on new connections (since v0.2.171).** Before v0.2.171, a gateway whose inbound-connection queue was full could stop reading all UDP and QUIC traffic until the queue drained. Now it drops only the new handshake and logs at WARN "Inbound connection notifier queue full; dropping completed gateway handshake". The joining peer tries again. An occasional line under heavy join load is harmless. If it appears all the time, the node is overloaded. Also since v0.2.171, a streamed message on a native QUIC connection is retried up to two times when the peer has not yet allowed another stream. Before, it was dropped.

**Outbound connections no longer hang when your node is busy (since v0.2.175).** Before v0.2.175, if your node's internal send queue was full, a new outbound connection attempt could wait with no time limit before it started. The 10-second outbound timeout covered only the handshake after it. Now handing the attempt to the transport waits at most 2 seconds. Then the node gives up and logs at WARN "Outbound connection send queue full; failing connect attempt", with the peer's address. The 10-second limit now covers the whole attempt. The other peer is not blamed: it is not put into backoff and its address is not marked as failed. An occasional line under heavy load is harmless. If it appears all the time, your node is overloaded. Reduce its load or give it more CPU and bandwidth. There is no setting for this limit.

**A peer restart no longer drops a working connection early (since v0.2.176).** When a peer restarts, it sends your node a new handshake from the same address. Before v0.2.176, your node closed the existing connection as soon as that handshake packet arrived, so a stray, duplicated or replayed packet could cut a working connection. Now your node starts the new handshake but keeps the old connection running. It switches over only when a packet arrives that decrypts under the new session key. If the handshake fails or does not finish within its deadline (about 5 seconds), the old connection carries on. The INFO log now says "Detected possible peer restart (new intro on established connection). Starting a handshake; the session is kept until it completes." instead of "Detected peer restart (new intro on established connection). Resetting session.". Also, packets that cannot be decrypted no longer keep a connection alive. A connection that receives only such packets is closed after the normal 2-minute idle timeout. There is nothing to configure.

**QUIC stall messages (since v0.2.173).** When a QUIC path stops delivering, the node logs "QUIC path: the peer stopped delivering on this path (see the stall reason); closing the path and falling back to UDP", or, with no UDP session, "QUIC path (no UDP fallback): the peer stopped delivering on this path (see the stall reason); closing the path". The second means the connection does not fall back to UDP.

**QUIC memory counts toward the connection limit (since v0.2.157).** When your node can send data over QUIC (`prefer` with a data share above 0, from `quic-data-percent` or the release's ramp, and `quic-max-paths` not 0), QUIC's memory is counted in the node's total and it lowers its connection limit so that QUIC uses at most an eighth of the machine's memory: roughly 48 connections at 1 GiB of RAM, 80 at 2 GiB, 161 at 4 GiB and 323 at 8 GiB, so the default `max-number-of-connections` (64 on peers since v0.2.169, 200 on gateways) is lowered on peers with less than roughly 1.3 GiB of memory and on gateways with less than about 5 GiB. It is never lowered below `min-number-of-connections`, `quic-max-paths` follows the lowered limit, and `config.toml` is not changed. The node logs this once at startup: at INFO ("Connection limit lowered from ... (the default value) to N for QUIC memory on this host") for the default, or as a warning ("max-number-of-connections X is more than QUIC's memory fits on this host (M MiB); running with N") for a value you set. Only a node with `quic-data-percent = 0`, `transport-quic = "shadow"` or `quic-max-paths = 0` keeps its full limit. The "Connection limit lowered" line appears only when you left `max-number-of-connections` at its default.

**Contract code is not re-sent to peers that have it (since v0.2.170).** On GET and PUT your node now sends the code hash first. If the other peer already has that code, only the state is sent. Both peers must run v0.2.170 or later; otherwise the full code is sent as before. A stored copy that fails the hash or size check is ignored and the full code is transferred. The node then logs a WARN such as "Evicting corrupted contract code entry from in-memory code cache" or "Contract .wasm blob on disk exceeds MAX_MODULE_BYTES; refusing to load" or "Contract .wasm payload on disk exceeds MAX_MODULE_BYTES; refusing to serve". If these keep appearing, check the disk holding your data directory.

**Peers default to 64 connections (since v0.2.169).** From v0.2.169, an ordinary (non-gateway) peer holds at most 64 connections by default (`max-number-of-connections`, `--max-number-of-connections`). Gateways keep the default of 200. Before v0.2.169 every node defaulted to 200, and that value was written into `config.toml`. On upgrade, a peer whose `config.toml` says `max-number-of-connections = 200` runs with 64 instead, even if you typed 200 yourself. It logs this at INFO as "Migrating persisted legacy max-number-of-connections default to small-world cap". To keep 200 on a peer, pass `--max-number-of-connections 200` on the command line or set it in the environment, or write a different value in `config.toml`. Any value other than 200 in `config.toml` is kept. The migration is also skipped when `min-number-of-connections` is above 64. Since v0.2.175 it applies only to a `config.toml` without `config-format` (written before v0.2.175). In a newer file, `max-number-of-connections = 200` is your choice and is kept. A gateway keeps any value written in its `config.toml`, and uses 200 when the key is absent, except that a peer newly switched to gateway mode whose `config.toml` holds the peer default 64 uses 200. Because `quic-max-paths` defaults to the connection limit, it is 64 on peers too. The QUIC memory cap above can lower the running limit further. Also since v0.2.169, the node merges bursts of updates to the same contracts into one broadcast over a 100 ms window, so neighbours get fewer redundant update messages. There is nothing to configure.

**Minimum connections and the `--help` text (since v0.2.181).** Your node tries to keep at least 25 connections (`min-number-of-connections` in `config.toml`, `--min-number-of-connections`, or `MIN_NUMBER_OF_CONNECTIONS`). Before v0.2.181, `freenet --help` said the default was 10. That was wrong: the node has used 25. `--help` now shows 25. The maximum (64 on peers, 200 on gateways) was already shown correctly. Behaviour is unchanged. If you set a minimum of 10 because of the old help text, you lowered it below the default: remove the setting to go back to 25.

**QUIC crash breaker (rule by role since v0.2.160).** Every node that runs QUIC has a crash breaker. It keeps a marker, `quic-crash-breaker.json`, in the node's data directory. The rule depends on the node's role.

*Peers (every ordinary node, on every platform, since v0.2.160).* A run counts only if it ends in less than 10 minutes and a panic in QUIC code was recorded during it. QUIC code means quinn, quinn-proto or Freenet's QUIC transport, or code those call while QUIC is running. After two counted runs in a row, the next start keeps QUIC off for 24 hours and logs "Several runs in a row with QUIC enabled ended early, so QUIC is off for this run". Later starts within those 24 hours log "QUIC stays off: several runs in a row with QUIC enabled ended early and the cooldown has not ended". Two runs is one fewer than the three crashes that trigger the automatic rollback after an update (§13), so the breaker acts first. A run with no QUIC panic does not count and starts the count again. That covers stops, restarts, logging off, reboots, and a SIGKILL from systemd, launchd, Kubernetes or `docker stop` after its stop timeout. The count also clears once a run passes 10 minutes, and when a run starts more than 24 hours after the one before it. The breaker does not catch a crash loop with no QUIC panic before it (a stack overflow, an out-of-memory abort, a segfault), runs that each last 10 minutes or more, or a fault that crashes once a day. Before v0.2.160, a Linux or macOS peer tripped on any abnormal end of a QUIC run, and a Windows peer needed three counted runs. On Linux and macOS the node also keeps `quic-crash-breaker-legacy.json`, which records what the old rule would have decided and never turns QUIC off. With telemetry on, each start sends a `quic_breaker_start` event with the breaker's decision.

*Gateways.* A gateway on Linux or macOS still trips on any abnormal end of a QUIC run (a crash, an out-of-memory kill, a SIGKILL, or closing the terminal of a foreground node). It logs "The previous run with QUIC enabled ended abnormally, so QUIC is off for this run." A gateway on Windows, and since v0.2.160 a gateway on any other platform, counts short runs instead and trips after three. A gateway trip keeps QUIC off for 15 minutes. This value is provisional and may be tuned. If the gateway trips again less than 24 hours after its last cooldown ended, the cooldown doubles each time: 30, 60 and 120 minutes, then at most 4 hours. A clean 24 hours, or a clean stop, starts the count again.

*Gateways restart themselves to get QUIC back (since v0.2.160).* A gateway installed with `freenet service install` runs under a service that sets `FREENET_SUPERVISED=1`. Such a gateway exits on purpose with code 42, and its service manager starts it again with QUIC on. This happens in two cases. First, its QUIC endpoint dies while it runs; the node logs "QUIC endpoint is down: its driver ended while the node held it..." first. Second, a breaker cooldown ends; the gateway waits until it has been up at least 90 seconds. Before the exit it logs at WARN "Gateway exiting for its service supervisor to restart it with QUIC on: its QUIC endpoint died" (or "...: the crash-breaker cooldown that kept QUIC off has ended"). This is a planned restart, not a crash, and it does not count toward an update rollback. A second endpoint death within 24 hours trips the breaker, so the restarts are bounded: about 20 in the first day and 12 a day after that. A gateway started by hand, or under a systemd unit without `FREENET_SUPERVISED=1`, does not exit for this. It keeps running on UDP until you restart it. In the systemd case it logs a warning that explains how to turn the restarts on. Peers never exit for this. With `quic-ignore-crash-breaker = true` a gateway does not exit when its QUIC endpoint dies.

**A panic inside the QUIC library no longer stops the node (since v0.2.164).** Freenet now uses its own build of the quinn QUIC library, `freenet-quinn` 0.11.13. That build adds one upstream fix that quinn has not released yet. Before v0.2.164, a panic inside quinn's endpoint or connection driver could abort the whole node process. Your node stopped with no clean shutdown, and the panic was close to the last line in the log. Since v0.2.164 the panic is caught and only QUIC is lost. The node logs at ERROR "A QUIC driver panicked inside quinn; the panic was caught. The QUIC endpoint is down and its connections are closed locally". A peer keeps running: its QUIC connections close, it reconnects to its peers over UDP, and it stays on UDP until the node restarts. A gateway installed with `freenet service install` takes the planned restart described above. It logs "Gateway exiting for its service supervisor to restart it with QUIC on: its QUIC endpoint died" and exits with code 42. That exit never counts toward an update rollback, and the crash breaker counts it only once. There is nothing to configure. If you see this error more than once, please report it with your log, because it points to a bug in the QUIC library.

*For every node.* On a node that sends data on QUIC, which includes a stock node on the release's ramp, a trip moves its data back to UDP for the cooldown: 24 hours on a peer, 15 minutes to 4 hours on a gateway. Clean stops, auto-update restarts and the macOS tray app's own Restart/Stop/Quit/update never trip it. An unreadable marker file keeps QUIC off for that run only. `quic-ignore-crash-breaker = true` (`--quic-ignore-crash-breaker`, `FREENET_QUIC_IGNORE_CRASH_BREAKER=1`) overrides the breaker everywhere. A flag or environment value is saved to `config.toml` and stays until you remove it there; since v0.2.175 only if it differs from the default. Starting with the override set erases the trip, so removing the override later does not bring the cooldown back.

**What the startup report includes (since v0.2.160).** With `telemetry-enabled` on (off by default since v0.2.178), the node now tells the project dashboard at each start which git commit your binary was built from, and whether it was built from modified ("dirty") source. Before v0.2.160 these two fields were always empty. A build that cannot work out its commit leaves both empty. A `cargo install freenet` build takes its commit from the crates.io package metadata, so it is no longer reported as dirty when unpacked inside another git checkout. The `freenet` binary also sends one `auto_update_state` report at each start. It says whether auto-update is off, how many update attempts have failed and whether updates are locked out, which version is held back and why, how long until it is retried, whether today's download budget is used up, and whether failed installs have stopped further installs. Text fields are cut to 120 characters. A node embedded as a library sends no such report. It contains no peer addresses and no contract content. To send none of this, set `telemetry-enabled = false`.

**`allowed-host` on a loopback bind (since v0.2.155).** When the node's API listens only on localhost (the default), it no longer adds the addresses the machine's hostname resolves to (such as its LAN address) to the accepted `Host` names. This skips a blocking hostname lookup at startup, which kept the API from listening for about 35 seconds on one macOS 26 machine. If you reach a loopback-bound node through a forwarder that keeps the original `Host` header (for example `192.168.1.20:7509`), add that address with `--allowed-host 192.168.1.20` (it can be given more than once). Otherwise the node rejects those requests.

**Stricter `Host` and `Origin` checks (since v0.2.157).** The node serves app and dashboard pages only when the browser's `Host` is `localhost` (any port), a private or LAN IP address (not `0.0.0.0` or `::`), an address inside `allowed-source-cidrs`, or a name added with `--allowed-host`. Otherwise it answers HTTP 403 `Host header not allowed for this node. To use a hostname or public address, start the node with --allowed-host <name>; a reverse proxy must pass the browser's Host header through unchanged.` On the default localhost-only API, the machine's own hostname (for example `http://my-laptop.local:7509`) is no longer accepted: use `http://localhost:7509` or `http://127.0.0.1:7509`, or add `--allowed-host my-laptop.local`. A browser WebSocket is accepted only when its `Origin` is the same IP address as its `Host`, now also for addresses in `allowed-source-cidrs`, which used to accept `Origin: null`; Freenet's own apps are not affected. A reverse proxy must pass `Host` through unchanged: Caddy does by default, nginx needs `proxy_set_header Host $http_host;`, Apache needs `ProxyPreserveHost On`. A proxy that rewrites `Host` to `127.0.0.1:7509` gets every browser connection refused.

### 6.3 Ports and firewalls

- **7509/TCP, localhost only** — dashboard and WebSocket API. Do **not** expose
  this to the internet; it is meant for your own browser and local tools.
- **31337/UDP** — peer traffic. Freenet's transport performs NAT traversal, so
  most home users need no router configuration. Opening/forwarding 31337/UDP can
  improve connectivity but is not required unless you run a gateway.

### 6.4 Running a gateway (advanced) {#gateway}

A gateway is a node with a stable public address that helps new peers join. To
run one you need a public IP and an open UDP port, and you start the node with:

```bash
freenet network --is-gateway \
    --public-address <your.public.ip> --public-port 31337
```

Gateways run "isolated" — they do not themselves bootstrap through other
gateways. Operating a public gateway is a service to the network; if you're
interested, coordinate with the project through Matrix so your gateway can be
listed in the official index.

**Gateways are named by role now (v0.2.134).** Documentation, configuration
examples, and published keys use `gw1.freenet.org`, `gw2.freenet.org`, … rather
than the machine names (`vega.locut.us`, `nova.locut.us`) used before, so a
gateway can move hosts without every example going stale. Public keys follow
the same scheme (`https://freenet.org/keys/public.gw2.pem`). This is a naming
change only: your node still discovers gateways automatically from
`https://freenet.org/keys/gateways.toml`, and nothing in your config needs
editing. Where you see an old host name in a third-party guide, expect the
role name instead.

<div class="page-break"></div>

# Part IV — The Operational Self-Check

Run this whenever you want to confirm your node is healthy — after installing,
after an upgrade, after a reboot, or just periodically. The whole check takes
about two minutes. Each step says what **good** looks like and where to go if
the step fails.

## 7. The Ten-Step Health Check

**Step 1 — What am I running?**

```bash
$ freenet --version
```

✅ Prints a version (e.g. `0.2.123`) with a git commit and build timestamp.
❌ "Command not found" → the install directory (default `~/.local/bin`) isn't on
your `PATH`, or Freenet isn't installed. → §2.

**Step 2 — Is the service healthy?**

```bash
$ freenet service status        # add --system for a system-wide install
```

✅ Service installed, active/running, recent start time, paths listed.
❌ Not installed → §2.2 / `freenet service install`.
❌ Installed but stopped → `freenet service start`, then re-check. If it stops
again, go to §11.1.

**Step 3 — Does the node answer locally?**

Open `http://127.0.0.1:7509/` in a browser, or:

```bash
$ curl -sf http://127.0.0.1:7509/ >/dev/null && echo OK
```

✅ Dashboard loads / `OK`.
❌ Connection refused → the node isn't running or the WS port was changed → §11.2.

**Step 4 — Is it the version I think it is?**

Compare `freenet --version` (the binary on disk) with the running service's
version shown in `freenet service status`.
❌ They differ → the node is running an old binary; restart the service, and if
it persists run `freenet service doctor` (§11.3).

**Step 5 — Are there peers?**

```bash
$ fdev query
```

✅ Shows open connections to other peers.
❌ No connections after several minutes → §11.4 (connectivity).
*(No `fdev`? It's optional — the dashboard's **Diagnostics** tab
(`http://127.0.0.1:7509/#diagnostics`, since v0.2.175) also shows network state,
and you can skip to Step 6.)*

**Step 6 — Anything alarming in the logs?**

```bash
$ freenet service logs --err
```

✅ Quiet, or only transient warnings.
❌ Repeated errors — note the message and match it against §11's symptom table.

**Step 7 — Am I up to date?**

```bash
$ freenet update --check
```

✅ "Already up to date" (or it names a newer version — see Part VI to decide).
Supervised installs update themselves; if this reports you are several versions
behind *and* you installed the service, something is blocking updates → §11.3.

> ⚠️ **This step matters more than it used to** (v0.2.133): the network now
> enforces a minimum compatible version at the connection handshake. A node
> that falls too far behind isn't just missing features — every peer refuses
> its connections and it is cut off entirely. See §13.

**Step 8 — Disk headroom.**

```bash
$ df -h ~/.local/share/freenet
```

✅ Free space comfortably above 1 GiB. Freenet bounds its own hosting storage
(§17), but logs and databases still need room.

**Step 9 — Clean restart survives.** *(optional but recommended after upgrades)*

```bash
$ freenet service restart && sleep 10 && freenet service status
```

✅ Comes back to running; dashboard loads again.

**Step 10 — Deep diagnostics.** *(optional)*

```bash
$ fdev diagnostics
```

✅ Prints detailed node state: network info, subscriptions, metrics, uptime.
This is the same information a diagnostic report captures (§10).

> **Make it a habit:** steps 1–3 alone (version, service status, dashboard)
> catch the vast majority of problems and take under 30 seconds.

## 8. Reading the Signals <span class="badge badge-upd">UPDATED</span>

Six numbers the node uses to talk to its supervisor are worth knowing, because
you will see them in logs and `systemctl` output:

| Exit code | Meaning |
|---|---|
| `0` | Clean, requested shutdown. Normal. Since v0.2.174 the node no longer exits with 0 when its update checker dies (see `46`). Since v0.2.181 the macOS service, the macOS menu-bar app and the Windows tray app stop only when they themselves are asked to stop (launchd stopping the service, or Quit/Stop in the tray). Any other exit 0, for example after `kill <node pid>`, is restarted (§11.1). |
| `42` | "Restart me." Usually this means a new release is available, and the supervisor runs `freenet update` and restarts. It is also used when the node's network listener stops for good. During an upgrade this is **normal and healthy**. If it repeats without an upgrade, see §11.1. |
| `43` | "Another Freenet node is already running on the dashboard port." The node checks the port before it starts. If it cannot tell what is listening, it also reports 43. The wrapper resolves genuine orphan conflicts itself; if you see this repeatedly, see §11.2. |
| `45` | "I crashed right after starting." The node's listener, QUIC socket or database failed fatally within 60 seconds of starting. Only supervisors that understand it get this code: Linux systemd units from `freenet service install`, the runit service (since v0.2.180), Docker, and, since v0.2.168, the macOS launchd service from `freenet service install`. The supervisor runs `freenet update`, which can roll back a bad update or install a fix. If that changes the binary, the node restarts at once. Otherwise the supervisor waits and counts it as a crash. Older supervisors, the macOS menu-bar app and the Windows tray app still get `42`. |
| `46` | "My update checker stopped." Since v0.2.174, if the node's background update check dies with an internal error, the node exits with 46 so that its supervisor restarts it. Before v0.2.174 the node exited with 0 in this case. The macOS launchd service and the Windows tray app treated that as a deliberate stop, so the node stayed down and never updated again. Supervisors treat 46 as an ordinary failure and restart the node with backoff, within their usual crash-loop limits. The systemd service, the macOS command-line service, the Nix wrapper and Docker (unless auto-update is turned off there) also run `freenet update` first. The Windows tray app and the macOS menu-bar app run `freenet update` only right after an update, or after 3, 6, 12, 24 and 48 failures in a row. If the error happens on every start, they stop retrying after about 50 failures (roughly 4 hours). Since v0.2.175 a probation marker more than an hour old no longer makes them run `freenet update` after an exit 46 (§13). Exit 46 never triggers an automatic rollback. `systemctl` shows it as a failure. If it repeats, capture a report (§10) and ask for help (§12). |
| `47` | "Another program holds my dashboard port." Since v0.2.179, when the start-up check finds a program that is not Freenet listening on the dashboard/API port (7509 by default), the node exits with 47. When it can identify the program, the error names it: "Error: Port 7509 (127.0.0.1:7509) is occupied by another process (&lt;name&gt;, PID &lt;pid&gt;). Stop that process or start Freenet on a different port with --ws-api-port." Supervisors (systemd, the macOS service, the runit service, Docker and Nix) treat 47 as someone else's conflict. They never kill Freenet processes and never roll back. systemd, the macOS service, Docker and Nix never run `freenet update` on 47. Since v0.2.180 the runit service and the install.sh terminal loop run `freenet update` once before they give up, in case a faulty release caused the 47 (§2.2). The systemd service retries about 5 times within two minutes and then stops, and `systemctl` shows a failure. The macOS service backs off and gives up after 50 tries. Before v0.2.179 this case was reported as 43. If the port is free at the check but taken a moment later, the node exits with 1, as in v0.2.178 (§11.2). |

## 9. Correct what needs correcting — the principle

The self-check is designed so that **every failing step points at a fix**:

- Steps 1–2 fail → installation problem → Part II.
- Steps 3–4 fail → service/binary problem → §11.1–11.3, `freenet service doctor`.
- Step 5 fails → network problem → §11.4.
- Step 7 fails → update pipeline problem → Part VI.
- Anything you can't classify → generate a diagnostic report (§10) and ask for
  help (§12).

## 10. Diagnostic Reports <span class="badge badge-upd">UPDATED</span>

When you need help — or want a snapshot of node health for your own records —
generate a diagnostic report:

```bash
$ freenet service report
```

The report bundles: system info (OS, architecture, hostname), exact version and
build info, recent logs (main and error), your config file (redacted since v0.2.177; see below), and — if the node is
running — its live network status queried over the local WebSocket API. You'll
be prompted for a one-line description of the problem. Since v0.2.177 the
command then shows a summary and asks before it uploads anything (see below).
After you confirm, the report goes to the Freenet diagnostic server and you
get a reference to share in chat or an issue.

Useful variants:

```bash
$ freenet service report --local report.json   # save locally, upload nothing
$ freenet service report -m "node has no peers since yesterday"
$ freenet service report --no-message          # skip the description prompt
$ freenet service report --yes -m "no peers since yesterday"   # unattended upload
```

**Confirmation and config redaction (since v0.2.177).** Before sending,
`freenet service report` now shows a summary: version, OS, log size, the size
of your description, how many config values were redacted, and whether live
node diagnostics are included. Those diagnostics carry your peer id, ring
location, public address, connected peers' addresses and the keys of contracts
you subscribe to. It then asks `Upload this report to https://...? [y/N]`.
Type `y` or `yes` to upload. Any other answer prints "Report not uploaded.",
shows your description again so it is not lost, and suggests `--local <PATH>`.

**Reports say why logs are missing (since v0.2.181).** If `freenet service report` cannot collect your logs, the summary's "Logs:" line now gives the reason instead of just a size of 0 B. Examples: "no log files found in &lt;log dir&gt;", "log files are empty in &lt;log dir&gt;", or "cannot list log directory &lt;dir&gt;: Permission denied (os error 13)". An unreadable file gives "cannot &lt;action&gt; &lt;file&gt;: &lt;error&gt;", where the action is stat, open or read. If some logs were collected and others failed, the line adds "; incomplete: &lt;reason&gt;". Up to three reasons are listed, separated by "; ", then "; and N more". The same text is saved in the report as `logs_error`, redacted like the rest. A permission error often means you ran the command as a different user from the service. Run it as the service's user, or with rights to read the log directory. There is nothing to configure.

When stdin or stderr is not a terminal (a script, cron or CI), the command
refuses to upload unless you pass `--yes` (`-y`), and stops with "Not
uploading: stdin or stderr is not a terminal ...". It also skips the
description prompt there, so pass `-m` if you want one. Before v0.2.177 such
runs uploaded without asking.

Privacy note: the report contains your logs and config. Use `--local` first if
you want to inspect exactly what would be sent. Since a report uploads your
logs wholesale, v0.2.134 added log-side redaction of credentials that external
services can echo back: an authorization token or key returned in a collector's error
body is stripped before that body reaches the log, and any `user:password@`
embedded in a configured endpoint URL is stripped from every log line. That
protects the metrics-collector credentials described in §19.

Since v0.2.177 your `config.toml` is no longer uploaded as-is. Only settings
known to be safe keep their values: numbers, flags, mode names and tuning
options such as `mode`, `log-level`, `max-number-of-connections` and
`transport-quic`. `network-address` and `ws-api-address` are kept only when
they are loopback or `0.0.0.0`/`::`. Everything else becomes `<redacted>`:
public address and port, ring location, blocked addresses, allowed hosts,
paths, key files, telemetry and OTel endpoints, any value inside a
`[section]`, and any setting the report does not recognise. A config that is
not valid TOML is left out. Your home directory is replaced by `~` in the
logs, config and diagnostics. Since v0.2.179 the user name in other
accounts' home and profile folders is replaced by `<user>` in more path forms:
/home, /Users, /media, /run/media, C:\Users, C:\Documents and Settings,
WSL and Cygwin paths such as /mnt/c/Users/&lt;name&gt;, /Volumes, file:// URLs,
JSON-escaped and percent-encoded paths, and `~name/` paths. In the logs and
diagnostics (not the config), most other mentions of your own user name also
become `<user>`. The names come from USER, USERNAME, LOGNAME and SUDO_USER, and
from your home folder's name when it sits directly under /home, /Users or
C:\Users. Names shorter than 3 characters, all-digit names and generic names
such as `root` or `freenet` are never replaced. Before v0.2.179 only the folder
right after /home/, /Users/ or C:\Users\ was replaced, so other path forms and a
login name that differs from the folder (for example `bob.CORP`) went out
unchanged. Other paths can still contain your name, so check a `--local` file
before you share it. On Unix, files written with `--local` are
readable only by you (mode 0600). Logs still contain peer IP addresses, so
send a `--local` file privately. If the node isn't reachable when
the report is generated, the report says *why* (connection refused, timeout, …)
rather than silently omitting network status — that distinction itself is a
useful diagnostic.

**Where reports go, and uploading from behind a corporate proxy (v0.2.143).**
Reports now upload to `telemetry.freenet.org`, the same role-based name the
telemetry endpoint moved to in v0.2.134 (older releases still use the previous
address, which the server keeps open for them). Uploading a report is also the
one thing your node now does that **trusts your operating system's certificate
store** as well as Freenet's bundled one. That lets `freenet service report`
work on networks where an administrator inspects HTTPS through a proxy whose
certificate is installed on the machine. Since v0.2.172, `freenet update` and
auto-update trust the OS certificate store too (see §13).
If an upload fails, the error now ends with the fallback: re-run with
`--local <PATH>` and send the file privately to a Freenet developer — for
example as a direct message on Matrix, not in the public room, since it holds
your (redacted) config and recent logs.

<div class="page-break"></div>

# Part V — Correcting Problems

## 11. Troubleshooting by Symptom

### 11.1 The node won't start, or keeps stopping <span class="badge badge-upd">UPDATED</span>

1. `freenet service logs --err` — read the last few lines; the node states its
   reason for exiting.
2. Check for the **disable marker**: if you (or someone) ran
   `freenet service disable`, the node refuses to run by design. Fix:
   `freenet service enable`.
3. Crash loops are handled with backoff by the supervisor (10 s doubling up to
   5 min). If crashes started **right after an update**, do nothing for a few
   minutes: the node counts probation crashes and **rolls itself back
   automatically** to the previous known-good version (§14.2). If crashes are
   unrelated to an update, capture a report (§10) and ask for help (§12).

**macOS command-line service: fast restart loops back off and stop (since v0.2.168).** This applies if you installed with `freenet service install` on macOS. Before, if the node exited with 42 in under 60 seconds and `freenet update` found nothing to install, the launchd wrapper restarted it every 2 seconds forever. Now the wrapper waits 10 seconds, then doubles the wait each time up to 5 minutes. It counts each one as a failure and logs "Rapid exit 42 (Ns < 60s) with nothing to update (exit N, attempt N); backing off N seconds...". A fatal start-up failure in the first 60 seconds now exits with 45. The wrapper then runs `freenet update`. If that rolls back a bad update or installs a newer version, you see "Post-crash update/rollback applied (exit 45); restarting..." and the node restarts at once. If nothing changed, the wrapper logs "Exited with code 45, restarting after backoff...", counts a failure and waits as above. After 50 failures in a row the wrapper gives up. A run that lasts 5 minutes or more clears both the failure count and the wait. An exit 42 after a run of 60 seconds or more is still a normal restart. The wrapper is rewritten automatically when the node updates, so there is nothing to configure. To read these messages, run `log show --predicate 'process == "logger"' --info`. The macOS menu-bar app and the Windows tray app are not affected.

**A node that exits on its own is restarted on macOS and Windows (since v0.2.181).** Before v0.2.181, the macOS command-line service (`freenet service install`), the macOS menu-bar app and the Windows tray app treated any node exit with code 0 as a request to stop. If the node exited 0 by itself, for example because something sent it SIGTERM directly, the wrapper quit too and the node stayed down. Since v0.2.181 the wrapper stops only when it is told to stop: launchd stopping the service (`launchctl`, logout or shutdown), or Quit/Stop in the tray. Any other exit 0 counts as a failure. The wrapper restarts the node after a wait that doubles up to 5 minutes, and gives up after 50 failures in a row. It does not run `freenet update` for this. The macOS service logs "Node exited cleanly (exit 0) without wrapper shutdown signal (attempt N); restarting after Ns backoff...". Once you have asked a wrapper to stop, it just exits, whatever exit code the node then gives. To stop the node for good, stop the service or quit the tray app, not just the node process. There is nothing to configure.

**Update checks blocked after a clock change (fixed in v0.2.174).** The node limits how often it asks GitHub for updates, and it saves that limit with a timestamp. Before v0.2.174, if the system clock was wrong when the timestamp was saved, or later jumped backwards, update checks could stay blocked until the clock caught up. Since v0.2.174 the node discards a saved timestamp more than 10 minutes in the future, and checks resume at once. The log shows "GitHub-poll bucket is dated in the future; starting it afresh" at INFO. There is nothing to configure. Separately, a node whose update checker dies now exits with 46, not 0, so its supervisor restarts it (§8).

### 11.2 Port already in use / exit code 43 / dashboard unreachable <span class="badge badge-upd">UPDATED</span>

> **Restarting immediately after a stop is more reliable in v0.2.136.** The
> check for "is another node already running?" used to be fooled by the socket
> of a process that was still dying, so a restart issued a moment after a stop
> could fail with a port conflict against a node that no longer existed. The
> check now retries past that. If you previously had to wait a few seconds
> between `stop` and `start`, you no longer do.

- Another process (often an orphaned old Freenet process) holds the network
  port. The supervisor kills genuine orphans automatically (up to 3 attempts);
  if the conflict persists, a *different* application owns the port — find it
  (`ss -ulpn | grep 31337` on Linux) and either stop it or move Freenet with
  `--network-port`.
- **Since v0.2.144 the Linux service also clears a leftover node on the *same*
  version.** Before, its start-up check only stopped an orphaned
  `freenet network` running an *older* release. A same-version leftover — for
  example a node you started by hand that kept running after you logged out —
  was spared, so the service started, found the port taken, and stood down,
  leaving that unsupervised node running. Now any orphaned `freenet network`
  of your own user is stopped first, whatever its version, except one started
  with its own `--ws-api-port` or `--config-dir` (a deliberately separate
  instance) or one that another systemd service is running. The log line to
  look for is `freenet pre-flight: stopping orphaned node <pid>`. An existing
  unit picks this up on its own: the next update rewrites a unit file that
  differs from the current template.
- **Since v0.2.180 the macOS service no longer stops a node you started yourself.** Before v0.2.180, the macOS service wrapper ran `pkill -f "freenet network"` for your user when it started, and again on every port-conflict retry. The tray wrapper and `freenet service doctor` did the same on other Unix systems. That killed any `freenet network` you were running by hand in a terminal, and any separate instance. Since v0.2.180 they stop only a real orphan: a process owned by your user, whose parent is launchd/init (PPID 1), whose program is `freenet` or `freenet-bin` running `network`, and that was not started with `--ws-api-port`, `--config-dir` or `--data-dir`; since v0.2.181, also not one that launchd started directly in your session (see below). The orphan gets SIGTERM and up to 12 seconds to exit (45 seconds since v0.2.181, see below). It gets SIGKILL only if it is still the same process (same PID and start time). In the service log, look for `Reaping orphaned freenet node PID <pid> (PPID=1)`. If the port conflict continues after 3 attempts, the log says `Port conflict persists after 3 reap attempts (another supervised or non-orphan process may hold the port)`. Since v0.2.181 the service also checks for a newer release a few times while this goes on (§13). Then run `freenet service doctor` or stop the other node yourself. Older versions told you to run `pkill freenet` here, and you no longer need to. Before v0.2.181 there was one exception: your own LaunchAgent running `freenet network` with no flags was treated as an orphan. Since v0.2.181 it is not (see below).
- **An out-of-memory kill of a helper process no longer restarts the node (since v0.2.167, Linux).** The systemd service that `freenet service install` sets up caps memory with `MemoryMax` (2G before v0.2.174; sized for the machine since then, see the next item). Before v0.2.167, if the kernel's OOM killer killed any process in the service other than the node itself, systemd stopped and restarted the whole service. That restart counted toward the crash-loop limit (5 starts in 120 seconds) and, right after an update, toward the crash-loop rollback (§13). So one memory spike in a helper process could stop the service or roll back a good update. Since v0.2.167 both the user unit and the `--system` unit set `OOMPolicy=continue` in their `[Service]` section. The kernel still kills the process that ran out of memory, and the journal still records the OOM kill, but systemd leaves the node running. This needs systemd 243 or newer; older systemd logs the line as unknown and ignores it. You don't need to do anything: the next update rewrites a unit that matches the old template. If you edited the unit by hand and the updater's hash record shows the edit, the updater leaves the unit alone. Then add `OOMPolicy=continue` under `[Service]` yourself and run `systemctl daemon-reload` (with `--user` for a user install), or reinstall with `freenet service install`. On older installs that have no hash record, the updater treats the unit as its own and rewrites it, which drops any hand edits. If the node process itself is OOM-killed, the service still restarts as before.

- **Since v0.2.181 the macOS service clears a leftover node on the same version (exit 43).** Before, on exit 43 the wrapper stopped the port holder only if it was an orphan running a *different* version. A same-version leftover was left alone: the wrapper logged "Another instance (current version) is already running, exiting cleanly" and quit, and the old node kept running unsupervised. Now the wrapper stops any real orphan on exit 43, whatever its version (same rules as above), then restarts the node. The log says "Reaped orphaned freenet node holding the port on exit 43 (attempt N/3), relaunching". After 3 tries it logs "Exit 43 persists after 3 orphan reap attempts ..." and backs off. If no orphan is found, it logs "Another supervised or user-run instance is already running, exiting cleanly" and exits. Other port conflicts still log "Port conflict persists after 3 reap attempts ...".
- **Your own LaunchAgent is no longer killed (since v0.2.181).** A process launchd runs directly in your user session (one listed by `launchctl list`) is not treated as an orphan, even with no flags. You no longer need `--config-dir` to protect it. A process started with `nohup` or `disown` is not listed there and can still be reaped. If `launchctl list` fails or takes over 5 seconds, the wrapper leaves the process alone, logs "launchctl list failed while checking port holder on exit 43 ...", and retries later.
- **Orphans get 45 seconds to shut down (since v0.2.181, was 12).** The macOS service, the tray and `freenet service doctor` now wait up to 45 seconds after SIGTERM before SIGKILL, so the node's 30-second shutdown drain can finish. `doctor` prints "Reaping stale 'freenet network' processes (waiting up to 45s for graceful drain)...". A stop or restart that clears an orphan can take up to about 45 seconds longer.

- **The service's memory limit is sized for your machine (since v0.2.174, Linux).** Before v0.2.174, `freenet service install` always wrote `MemoryMax=2G` into the systemd unit, whatever the machine's RAM. Since v0.2.174 both the user unit and the `--system` unit get 3/4 of the machine's RAM, at least 2 GiB and at most 4 GiB, rounded down to a multiple of 128 MiB and written in MiB. Examples: `MemoryMax=2048M` with about 2.67 GiB of RAM or less, `MemoryMax=2304M` with 3 GiB, `MemoryMax=3072M` with 4 GiB, and `MemoryMax=4096M` with about 5.33 GiB or more. If the node cannot read `/proc/meminfo`, it writes 2048M as before. On machines with less than about 5.33 GiB the limit stays below the machine's RAM, so if the node runs away with memory, systemd kills the node instead of the kernel's OOM killer picking some other process. There is nothing to configure. The next `freenet update` rewrites a unit that matches the old template with the new value. It leaves a unit you edited by hand alone. To pick up the new value there, reinstall with `freenet service install` (add `--system` for a system install), or set `MemoryMax=` yourself and run `systemctl daemon-reload` (with `--user` for a user install). Check the value with `systemctl show freenet -p MemoryMax` (with `--user` for a user install).
- **System-wide installs now set the right owners and permissions (since v0.2.168, Linux).** Freenet runs with a strict umask (077) so its secret files stay private. Before v0.2.168, `sudo freenet service install --system` used that umask for everything it created as root. The unit file `/etc/systemd/system/freenet.service` and its `freenet.service.hash` record could end up readable only by root (mode 600). `~/.local`, `~/.local/state` and `~/.local/state/freenet` in the service user's home could end up owned by root with mode 700. The service user then could not write its logs, and `freenet update` run without root could not read the unit to check it. Since v0.2.168 the install writes the unit and hash record as 644. It creates or repairs `~/.local` and `~/.local/state` as 755 and `~/.local/state/freenet` as 700, all owned by the service user. It no longer creates node data directories as root while it installs. It also checks the service user name. It refuses a name that is empty, is `.` or `..`, starts with `-`, or contains `:`, `/`, `\`, spaces, control characters or non-ASCII characters. It still refuses `root`. If an older install left these files wrong, run `sudo freenet service install --system` again. An update run as root (the normal system-service case) also fixes the unit and hash record permissions by itself.
- **Another program on the dashboard port (exit 47, since v0.2.179).** If the log or terminal says "Port 7509 (...) is occupied by another process", Freenet is not the cause and restarting will not help. Stop the named program, or move Freenet with `--ws-api-port 7510` (then open http://127.0.0.1:7510/). The service does not roll back or kill anything because of this conflict. Since v0.2.180 the runit service and the install.sh loop check once for a newer release before they stop (§2.2).
- **Port taken just after the start-up check (since v0.2.179).** If the port is free at the check but taken a moment later when the node binds it, the node exits with code 1, as in v0.2.178. The service then runs `freenet update` and restarts, so a node that hits this can still pick up a later fix. The error now has a second line naming the holder when it can. For another Freenet node it says "Another freenet instance is listening on <address>. If freenet is installed as a service, use 'freenet service stop' before running manually." For another program it names the port, the process and its PID. A program listening only on the other loopback address (for example an IPv4-only `ssh -L` tunnel on 127.0.0.1 while the node uses [::1]) does not stop the node.
- Dashboard specifically unreachable while the node runs: confirm the WS API
  port (default 7509) wasn't customized, and that you're browsing from the same
  machine — the API binds to localhost.

### 11.3 Node seems stuck on an old version

Symptoms: `freenet update --check` says a newer version exists for days; or
`freenet --version` (binary) disagrees with the running service.

```bash
$ freenet service doctor      # add --system for system-wide installs
```

`doctor` re-points the service at the current binary, reaps stale orphaned
`freenet network` processes still holding the port on an old binary, and
restarts cleanly. It fixes the classic "frozen on an old version" state that a
plain `restart` cannot. After running it, re-do self-check steps 2–4 and 7.

Also remember: **unsupervised** nodes (installed with `FREENET_NO_SERVICE=1`, or
hand-run with `freenet network`) do not auto-update at all — see §14.3. And
**dev/dirty builds** never auto-update by design.

**Node restarting by itself on Windows (fixed since v0.2.146).** Before v0.2.146, some ordinary network events could stop a node's network listener and make it exit and restart. On Windows this included an oversized packet or a network reset caused by a remote host. The log showed `Fatal UDP recv_from error, listen task exiting`, and the exit code was usually 42, so it looked like an update. Since v0.2.146 the node drops the bad read and keeps running, and logs a warning instead: `UDP recv_from error, dropping the read and continuing`. To keep the log readable, it writes at most 5 of these warnings a minute for each class of error and reports how many it skipped. Errors caused by remote peers never stop the node. It exits only when its network socket really is unusable, or when the socket has kept failing with unrecognised errors (at least 1000 of them, with no successful read) for at least a minute. In both cases the supervisor restarts it as before. There is nothing to configure. If you still see the "Fatal" line after updating, capture a report (§10) and ask for help (§12).

**A bad packet from a peer no longer crashes the connection (since v0.2.148).** Before v0.2.148, two kinds of packet from another peer could make your node panic while reading from that peer. One was a packet too short to be valid. The other was a packet that came from a real connected peer but that your node could not read, for example one using a message format from a newer Freenet release. Your log showed a panic message and your node lost its connection to that peer. While newer and older versions were mixed on the network, this could keep happening. The rest of the node kept running. Since v0.2.148 there is no panic. A packet that is too short is treated like any other packet that fails decryption: it is dropped quietly, but many of these in a short time can still close the connection. An unreadable packet from a connected peer is dropped, the connection stays open, and the node writes one warning per connection: `Dropping authenticated packet that does not decode; later ones on this connection log at debug`. The warning names the peer's address and version. It is harmless and there is nothing to configure. If you see it for many different peers, your node may be out of date: see §11.3.

**Update refused with "Refusing to install" (since v0.2.168).** Since v0.2.168, `freenet update` and auto-update check a release more strictly before installing it. The release information GitHub returns must be for exactly the version requested. The new version must be newer than the one you run. The downloaded `freenet` binary must report that same version when it is run. The archive may not contain links, and the binary must be a regular file. If any check fails, nothing is installed and the log shows one of: `Release tag mismatch: requested vX, API returned vY. Refusing to install.`, `Refusing non-upgrade install: target version X is not newer than current version Y.`, `Downloaded binary version mismatch: expected X, got Y. Refusing to install.`, or a line starting `Security error:`. Your node keeps running its current version. Some of these failures count toward the same install-failure limit as a bad checksum or signature: the version checks and the check on the extracted binary. Repeated ones stop further install attempts for a while. Other failures, such as a tag mismatch or an archive that contains links, are treated as temporary and retried after the normal cooldown. On a normal network you will never see them. If you do, a proxy, mirror or something else between you and GitHub may be serving the wrong files. Capture a report (§10) and ask for help (§12). `freenet update --force` skips only the "not newer" check, for a deliberate reinstall. It does not skip the other checks. There is nothing to configure.

### 11.4 No peers / can't join the network

0. **Check your version first** (v0.2.133): the transport handshake enforces a
   minimum compatible version, so a node that is too far out of date is
   *refused by every peer* — it looks exactly like a connectivity problem but
   is fixed by `freenet update`. Self-check step 7 rules this out in seconds.
1. Give a fresh node a few minutes — joining requires a round-trip through a
   gateway.
2. Check basic connectivity: can you reach the internet at all? Does your
   network block outbound UDP? (Some corporate/university networks do.) Freenet
   requires outbound UDP; without it the node cannot join.
3. Check the log for gateway errors (`freenet service logs`). The node fetches
   the gateway index from `https://freenet.org/keys/gateways.toml`. If that
   fetch fails, the log shows `Remote gateway fetch failed, falling back to local cache` and the node uses the cached `gateways.toml` in your config dir. Since v0.2.156 it also adds the official gateways built into the binary (gw1.freenet.org and gw2.freenet.org, plus gw3.freenet.org since v0.2.157) that your cache does not already list, and logs `Remote gateway index unavailable; added compiled-in fallback gateways` when it adds any; a cached entry wins if both name the same address. So a brand-new node can start while the index is down, where older versions refused to start. The built-in list is never used with `--skip-load-from-network` or in local mode.

   Also since v0.2.156, one bad gateway no longer stops the node. It skips a malformed index entry, a gateway whose public key is missing, unreadable or invalid, and a gateway whose hostname does not resolve, logs a warning for each (for example `Skipping malformed gateway entry in the remote index`, `Skipping gateway whose public key cannot be decoded` (before v0.2.179: `Skipping gateway whose public key is not valid hex`) or `Skipping gateway whose address cannot be resolved`), and carries on with the rest. A skipped gateway is not retried until the next restart. If a gateway's key can't be downloaded this time but a valid copy was saved earlier, the node uses that copy (`Using the previously cached key for this gateway`), and as long as at least one gateway from the index worked it also keeps that gateway's cached entry in `gateways.toml`. A few of these warnings are harmless. A regular (non-gateway) node fails to start only when no usable gateway is left: with `no configured gateway address could be resolved` if every gateway failed DNS, or otherwise `no configured gateway could be used (N skipped): ...` followed by up to five reasons. If you see either, check your DNS and network and any gateway key files you edited by hand, then ask in Matrix (§12).

   **Gateway keys in base58 (since v0.2.179).** A gateway public key can be 64 hex characters or base58 (at most 44 base58 characters). This works on the command line (`--gateway 203.0.113.5:31337,<key>`), in a gateway key file you edit by hand, and for keys served by the gateway index. Freenet always saves the key in your config directory as hex, so an older version can still read it. A key that does not decode to 32 bytes is refused. On the command line the error is `Invalid public key in --gateway (64 hex characters or base58): ...`. A bad key file or index key is skipped with `Skipping gateway whose public key cannot be decoded`. Before v0.2.179 only hex was accepted.

   **Emptying `gateways.toml` does not isolate a node.** If you set the file to an empty list (`gateways = []`) hoping to keep a node off the public network, a normal `freenet network` node ignores it. It fetches the network's gateway list (the remote index, or the built-in list if the index is unreachable), joins, and overwrites the file. Since v0.2.174 it logs a warning on that boot that starts `gateways.toml is an empty list, which does not isolate a node`. To keep a node isolated, run it with `--skip-load-from-network` (for example `freenet network --skip-load-from-network`); it then leaves `gateways.toml` alone. For a single node with no network at all, use `freenet local`. Also since v0.2.174, Freenet never writes an empty `gateways.toml` itself. Older versions could, after a `freenet local` run with no `--gateway` or a first boot while the index was unreachable. A missing file works the same as an empty one, so you can delete a leftover empty file.
4. **Did you ever run `freenet local` on this machine?** (fixed since v0.2.145) Before v0.2.177, local mode and network mode used the same `config.toml`; since v0.2.177 `freenet local` uses `local/config.toml` (§6.1). Older `freenet local` runs saved a loopback address there as `network-address` (`::1`, or `127.0.0.1` in early releases). The next `freenet network` boot read it back and listened only on loopback, where no gateway can reach it, so the node never found any peers. Since v0.2.145, a normal (non-gateway) node ignores a stored `network-address` of exactly `::1` or `127.0.0.1`. It listens on all interfaces instead (`::`, or `0.0.0.0` for an IPv4 value) and fixes `config.toml` for you. On that one boot the log shows a warning that starts `Ignoring network-address ... from config.toml`. You don't need to do anything. If you really do want a loopback bind, for example on a private test network, pass `--network-address` (or set `NETWORK_ADDRESS`) together with `--skip-load-from-network`, both after the subcommand. `--skip-load-from-network` is remembered once set; the address flag is not and has to be passed every time. Gateways, and any other loopback address such as `127.0.0.5`, are left alone.
5. **Many joiners from one address** (since v0.2.162). A peer that has connected but not yet joined your node's peer set holds a slot in the transient budget (`transient-budget`, env `TRANSIENT_BUDGET`, default 2048). This limit is now enforced. One source, meaning one IPv4 address or one IPv6 /64, may hold at most a sixteenth of the budget and never less than 16 slots: 128 at the default. Further attempts from that source are refused until a slot frees up. When the whole budget is full, the node closes its oldest pending connection to admit the newcomer. `transient-ttl-secs` (env `TRANSIENT_TTL_SECS`, default 30) no longer frees a slot: an expired pending connection keeps its slot until it is promoted or closed. The log shows `Transient connection refused: its source holds its share of the budget` or `Transient budget spent: closed the oldest unpromoted connection`, printed only at the 1st, 2nd, 4th, 8th occurrence and so on. On an ordinary node these are rare. Many of them on a gateway point to a flood of connection attempts, not a fault in your node.
6. **Joining retries are no longer refused because of their own earlier attempt (fixed in v0.2.164).** Each node decides whether to accept a new connection by comparing the candidate's score against the scores it saw recently. Before v0.2.164 that list kept the score from a joiner's first, refused attempt. A retry carried the same score, so it could never beat its own old entry. The node then refused that joiner on every retry (about every 25-30 seconds) for as long as it kept trying, even when no other node was competing. A new node could sit with very few peers for a long time. From v0.2.164 a node keeps one score per joining address. A retry replaces the joiner's old score and is compared only with other joiners. The fix works on the node that accepts or refuses connections, so it helps more as the network's peers and gateways run v0.2.164 or later. Keep your own node current with `freenet update`. There is nothing to configure.
7. **"RING_TRANSPORT_DESYNC" while joining (fixed in v0.2.164).** Before v0.2.164, a node that was still joining the network logged an error like "RING_TRANSPORT_DESYNC: transport has connections but ring topology is empty - connections are not being promoted or are being immediately pruned" at about every stats interval. This happened even when nothing was wrong. While your node joins, it keeps a connection to its gateway, and sometimes short-lived joining connections, that are not yet part of its ring, and those were wrongly counted. Since v0.2.164, connections to your configured gateways and transient joining connections are not counted, so the error no longer appears just because your node is joining. If you still see it on v0.2.164 or later, your node has no ring peers at all but holds some other connection that never made it into its ring. That is a real problem: work through this section and report it with your logs.
8. Still stuck → diagnostic report + ask in Matrix (§12).

**A peer on the same LAN as a gateway (since v0.2.167).** If your node sits behind the same router as a gateway, that gateway sees your LAN address (such as `192.168.1.20`), while every other gateway sees your public address. Before v0.2.167, the node took whichever address it heard last, so its own address could keep changing. If its ring location had been set from an observed address, the location changed with it. Now, once the node knows a public address, it ignores private or loopback ones and logs (at INFO) `connect driver: ignoring private ObservedAddress, a public own_addr is known`. That message is normal and needs no action. Accepted observations log `connect driver: updated own_addr from ObservedAddress`. Networks that are entirely on a LAN or loopback still use those addresses. A location you set in the config is never changed by observed addresses. Carrier-grade NAT addresses (100.64.0.0/10) count as public, so they are not filtered this way. If you move a node from a public network to one that is only a LAN, restart it so it can pick up the LAN address.

**Bogus address reports from peers (since v0.2.169).** When your node connects, peers tell it which address they see it on. Since v0.2.169, the node ignores a report that cannot be its own address and logs a WARN. A report with port 0, an unspecified address (0.0.0.0 or ::), a multicast address or the IPv4 broadcast address logs `ignoring invalid ObservedAddress (port 0, unspecified, multicast, or broadcast)`. A report that matches a peer you are already connected to or connecting to, an open transport, or a gateway in your configuration logs `ignoring ObservedAddress matching a remote peer, pending reservation, transient connection, open transport, or configured gateway`. Before v0.2.169, the node could take one of these as its own address, which confused its later connections. If such an address slips through anyway, the node now refuses that connection and logs `Refusing to add ring connection matching own_addr`. An occasional one of these lines is harmless and needs no action. If they repeat steadily and the node also has trouble keeping peers, report it with your logs. A gateway entry in your configuration whose key is this node's own key is not treated as a remote gateway, so a gateway node can still learn its own address.

### 11.5 "No file descriptors available" or resource errors <span class="badge badge-upd">UPDATED</span>

The node raises its own file-descriptor limit at startup to the kernel hard
limit automatically. If you still see `EMFILE`/fd errors on an unusual setup,
raise the hard limit for the service (systemd: `LimitNOFILE=`), then restart.

**Smaller memory use for finished results (since v0.2.181).** The node keeps recent operation results for about 60 seconds, for apps that join an operation late. This store is now capped at 2 MiB and no longer holds GET results, so a busy node no longer keeps tens of megabytes there. The INFO line "Session actor result cache is at its byte budget" is harmless. Rarely, a late-joining app gets "the operation finished but its result is too large to keep for a request that joined it late; retry to get it": retrying fixes it.

### 11.6 Disk usage growing <span class="badge badge-upd">UPDATED</span>

Hosted contract state is bounded by the disk budget (by default half the
disk space available to Freenet, since v0.2.173, capped at 5 GiB on a desktop
peer since v0.2.175 and at 32 GiB on a gateway or hosted-mode server — §17) and
evicted least-valuable-first. Since v0.2.130,
**logs are bounded too**: the node prunes its own log directory to a 512 MiB
budget in the background, overridable with the `FREENET_LOG_DIR_MAX_BYTES`
environment variable (shrink it on a quiet peer to hand back disk, or widen it
while chasing an intermittent fault). The compiled-WASM cache is also now
bounded by disk headroom, not just RAM (v0.2.126). If disk still grows
unboundedly, check the data directory with `du` and file an issue — nothing is
supposed to grow without a budget anymore.

**Contract and delegate log output is rate-limited (since v0.2.177).** Contracts and delegates can write log lines through your node (INFO, target `contract`). Before v0.2.177 there was no limit, so a buggy or hostile contract could fill your disk. Now one contract or delegate call can write at most 100 lines; after that the log says "invocation log budget of 100 lines used; further lines in this invocation are dropped". One contract can write at most 200 lines a second, and all contracts together about 2000, with a small reserve so quiet contracts keep logging when a noisy one is busy. Dropped lines are counted, and once that second has passed the node logs "contract log lines suppressed in the previous 1s window: N" for that contract. Each line is cut at about 1 KiB ("... [truncated, N bytes total]"). Newlines, terminal escape codes and other control characters are shown escaped, so a contract cannot fake a line from your node. The limits are fixed. A frequent suppression message just means that contract logs heavily.

**Disk the "Disk used" figure leaves out (v0.2.144).** On the dashboard's
hosting card, hover over **Disk used** for its breakdown. Besides state, WASM
and the compile cache — what the figure counts against the disk budget — it now
lists two things your node measures but does **not** count:

- **The database file.** Contract state lives inside it, so it is normally
  larger than the state figure; the tooltip says by about how much. That
  difference is dead space, other tables, database overhead, and any backup
  left by a migration. A large gap explains a `du` total well above "Disk used".
- **The webapp cache**, which is shared by every node run as the same user.

Either reads "not measured" until the node has first looked at it. Neither is
charged against the disk budget yet, so a budget alone does not bound them.

**Rejected uploads no longer leave disk behind (since v0.2.168).** When your node turns down a contract it was not already hosting (it fails validation, its state is invalid, it would go over the disk budget, or writing or upserting its state fails), the node now removes what it had stored for that contract. That means the contract's WASM code file, any partly written state, the size already charged to the disk budget, and any initialization left unfinished. Before v0.2.168, some of these failures could leave the code file in the contracts directory and keep its size in the "Disk used" figure. On a node that saw many bad uploads, "Disk used" could creep up for no visible reason. Code that another contract you already host also uses is kept, and a contract you already host is never removed because a storage read was inconclusive. If an unfinished initialization is failed, the node logs a WARN naming the contract and how many queued operations were dropped. If the cleanup itself fails, it logs a WARN naming the contract. Nothing needs configuring. Updating stops the leak, and space already leaked before the update is not reclaimed by this fix.

**Contract parameters are limited and counted (since v0.2.177).** A contract that is new to your node is refused if its parameters are over 256 KiB (262,144 bytes), whether it comes from your apps, another peer's PUT or a GET reply. It is not stored or forwarded. The app gets `contract parameters are N bytes, over the 262144-byte limit`, and the node logs a WARN "Rejecting contract with oversized parameters". Contracts your node already hosts, or whose parameters it still has on disk, are not affected. Also since v0.2.177, stored parameters count toward the disk budget: "Disk used" is now state + parameters + WASM + compile cache. It may read slightly higher after the upgrade, and eviction may start a little sooner near the budget.

**Evicted contracts no longer leave their code file behind (since v0.2.177).** When your node stops hosting a contract, it deletes the contract's WASM file unless another hosted contract uses the same code. Before v0.2.177 it sometimes worked out the wrong file name, for example after restoring a hosted contract by its id alone, and left the real file orphaned. Now it uses its contract index. You may see the informational WARNs "remove_contract: key's code hash differs from the instance index; removing the indexed code" or "remove_contract: the instance's index row is not a code hash; removing it". If the index has corrupted rows, the node keeps the file rather than risk deleting code still in use. Files leaked before the update are not cleaned up.


**Database file stays large after state shrinks (fixed in v0.2.175).** When your node hosts less state than before, for example after you lower `--max-hosting-storage` or `--max-hosting-disk`, the contract database file does not shrink at once. Freenet gives the space back when the node starts. Before v0.2.175, a file that had been compacted was compacted again only if it grew, so a node whose state shrank could keep a multi-GiB file indefinitely. Since v0.2.175, if hosted state has dropped to 60% or less of its size at the last compaction, a restart compacts the file again. The log shows `Hosted state shrank sharply since last compaction; re-evaluating compaction`. To reclaim the space, restart the node once.

Startup reclaim needs free space on the disk that holds the contract database (by default inside the data directory). Before it starts, the node needs at least 64 MiB free. Before it compacts, it needs one-eighth of the database's in-use size, at least 64 MiB and at most 256 MiB. If space is short, the node skips the step so a full disk cannot leave the database unable to start. It logs `Insufficient free disk space to safely trim or compact contract database; skipping` or `Insufficient free disk space to compact contract database safely; skipping`. If it cannot read the free space at all, it logs `Could not read available disk space on database mount; skipping compaction`. Free some space and restart.

**One hosting decision instead of several (since v0.2.173).** Your node used to drop hosted contracts through separate rules: a disk-budget LRU, a memory-pressure trim, a 7-day idle drop, and a cost-pressure "governance" ban with quarantine. Since v0.2.173 it makes one combined decision. That decision weighs six limits: disk, hosting RAM, update CPU, outgoing update bandwidth, update message rate, and (since v0.2.175) the number of unsubscribed contracts. While none of these limits is tight, nothing is evicted. When one is tight, contracts nobody subscribes to go first. Contracts that other peers subscribe to through you go next. Contracts that an app on your own machine subscribes to go last. A contract that is only passing through can push out only an unsubscribed one. The dashboard's governance view has been removed.

**A limit on unsubscribed contracts (since v0.2.175).** Your node now keeps at most 8,192 hosted contracts that nobody subscribes to through it, neither another peer nor an app on your machine. Subscribed contracts never count toward this limit, and it never evicts them. The limit exists because above 16,384 contracts, neighbors stop caching your node's list of hosted contracts, and every heartbeat then needs a full exchange. Half that leaves room for subscribed ones. There is no setting. If your node held more than 8,192 unsubscribed contracts before the update, it does not drop them at once. At startup it logs at INFO "Hosted contract count restored from storage exceeds the Tier-0 count bound; shedding excess unsubscribed contracts gradually, lowest-value contracts first". Each sweep then evicts at most about 1/32 of its unsubscribed contracts, lowest-value first, until it is under the limit. On the Hosting card, "tier-0 contracts" can show as the Closest limit (for example "8192 of 8192"). While over the limit, the card also says "Over the Tier-0 count bound; the node is pacing down lowest-value unsubscribed contracts across sweeps while keeping subscribed copies." This is a cache-type limit, not a fault. The Hosted tooltip gives the unsubscribed count, the limit, and how many contracts this limit evicted.

**Less churn at the unsubscribed-contract limit (since v0.2.179).** Before v0.2.179 a node at the 8,192 limit could get stuck in a loop. A contract that had just arrived looked about as valuable as ones held for a long time, so each new contract fetched for a GET or a relay could push out one already held, again and again. On a busy node this showed as a steady stream of `hosting_eviction_event` lines and of the INFO line "unified hosting decision shedding contracts under resource pressure". Now the node estimates demand only from reads that come after a contract arrives, and ignores reads from while it was subscribed. Regularly read contracts are much less likely to be pushed out. When a sweep evicts exactly one contract to make room for one just added, the "shedding contracts" line is logged at DEBUG instead of INFO. There is nothing to configure.

**Lowering a cap sheds hosted contracts gradually (since v0.2.175).** When a configured cap (`--max-hosting-disk` or `--max-hosting-storage`) drops below what your node holds, for example when a desktop peer goes from the old 32 GiB default to 5 GiB, the node no longer drops the whole excess at once. Each minute it sheds about 1/32 (about 3%) of its hosted state, at least 128 MiB. Unsubscribed, least valuable contracts go first. After a restart it waits one subscription lease before it starts, so your apps can re-subscribe first. Expect "Disk used" to fall over tens of minutes. If the data-dir disk has less than 1 GiB free, or the budget dropped because free disk space dropped and not because of a cap, the node sheds faster. There is nothing to configure.

**A node at its limit still accepts new writes (since v0.2.175).** Before v0.2.175, a node whose contract state had filled its budget could refuse every new PUT, every UPDATE that grew a contract, and new contract code, including writes from your own apps. Since v0.2.175, while the disk has at least 1 GiB free, the node accepts a write up to 64 MiB over the budget, then evicts the least valuable contracts to get back under it.

**Seeing updates refused at the disk budget (since v0.2.176).** When hosted state is at its disk budget, an update that would make a contract's state larger is refused. An update that shrinks the state or keeps its size is still accepted. A refused update relayed from another peer is dropped, and the node's later repair with the full state goes through the same check, so a hosted contract can stay out of date until room is freed. Since v0.2.176 the periodic INFO line `router_snapshot` carries `hosting_refused_growth_total` (all refusals) and `hosting_refused_growth_hosted_total` (refusals for contracts your node hosts and serves to others). They appear as `Some(N)`, running totals since start. A total that keeps rising means your node holds copies it cannot keep current. Give Freenet more disk space, or raise its hosting or disk limit.

**When contract code fills the disk budget (since v0.2.181).** Contract code (WASM files) and the compile cache count toward the disk budget. Before v0.2.181 the node never removed code to make room; it only evicted contract state. On a small budget, code alone could fill it, and the node then refused every new PUT, every growing UPDATE and all new code, with no way out. Now, if code leaves no room for state for 3 sweeps in a row (about 3 minutes) while writes are refused, the node evicts unsubscribed contracts, a batch at a time, until writes are accepted again. It picks only contracts whose code no subscribed contract uses, so the code file goes with them. Code with the fewest hosted copies goes first, then the least recently used. Contracts your apps or other peers subscribe to are never evicted for this. It does not happen in the startup grace period. The log shows INFO "Writes refused with contract code filling the disk budget, shed unsubscribed contracts".

Before evicting, the node checks whether dropping every eligible contract would make room for the smallest refused write. If not, it drops nothing. It also pauses after three batches in a row that got no code deleted, and then retries about once a day. When it skips, it logs at INFO, each time the reason changes, "Writes refused with contract code filling the disk budget, not shedding contracts for it". The `reason` is "shedding every eligible contract would not make room" or "the code of contracts already shed is not being deleted". The line also shows `smallest_refused_write`, `least_used`, `write_gate_bytes` (bytes) and `undeleted_code` (a count). If you see it, writes stay refused until you give Freenet more space: raise `--max-hosting-disk` or `--hosting-disk-pct`, or free disk on the data-dir mount. There is nothing new to configure.

**Relays host a contract before accepting a subscriber for it (since v0.2.175).** When another peer subscribed to a contract through your node, your node could record that peer as a subscriber even when it did not fully hold the contract. Such a contract did not count toward the hosting limits above, and the subscriber could be told it was subscribed and then get no updates. Since v0.2.175 your node first fetches the contract and adds it to its hosted contracts, and only then registers the subscriber. If it cannot host the contract, it answers "not found", so the other peer subscribes through a different peer. Reasons include the node being too busy to look the contract up, stored code and state that do not match or missing code, or the contract being evicted meanwhile. Every contract peers subscribe to through you now counts toward the hosting limits. There is nothing to configure.

**Tight disk frees the compile cache first (since v0.2.174).** The compile cache holds WASM that has already been compiled, and the node can rebuild it. When the disk stays tight, your node now deletes the least-recently-used compile-cache files before it evicts hosted contracts. It stops at 32 MiB, and it never deletes a file that was hit or written in the last 5 minutes. It logs "Reclaimed wasmtime compile cache under sustained tight disk before shrinking state budget" at INFO, with `files_removed` and `bytes_freed`. Some contracts may use a little more CPU next time they run, because they are compiled again.

The node also lowers its disk limit only after about 3 minutes (3 sweeps) of low free-space readings. So if another program briefly fills the disk, such as a download or a backup, your node no longer drops many hosted contracts. Checks before a write still act at once, so the node never writes past the disk that is really free. Before v0.2.174 a short dip could cause a burst of evictions, and a node with little state but a large compile cache could stop accepting new contracts. With an explicit `--max-hosting-storage` cap, the node does not prune the compile cache this way. There is nothing to configure.

Until v0.2.172, unused contracts were dropped after 7 days once enough closer peers held them. Since v0.2.173 this separate rule is gone. Idle, unsubscribed contracts are the first to go when a limit is tight, and are kept while there is room. Because state now follows the disk budget instead of a 1 GiB default, expect "Disk used" to grow after updating (§17).

**One log line per eviction (since v0.2.173).** Each time your node evicts a hosted contract, it writes an INFO line "hosting_eviction_event" under the log target `freenet::hosting::eviction`. The line gives the reason, the contract's ring distance, its age in seconds, its state size in bytes, how often your own apps and other peers read it, and how many local and downstream subscribers it had. It names the contract only by a 4-byte key prefix. Many of these lines in a busy period usually mean a limit is full and eviction is working. To hide them, filter out that log target. Separately, a node that is only relaying a PUT while its hosting is full of subscribed contracts may forward it without keeping a copy; if that forward fails, it reports a retryable failure.

**Updates that arrive just as a contract is evicted (since v0.2.176).** Your node might evict a hosted contract while an update relayed by another peer waits to be merged into it. Before v0.2.176 the merge then failed with a "missing contract parameters" ERROR, and the node fetched the parameters again for no reason. Now the node first checks whether it still hosts or uses the contract. If not, it logs only at DEBUG "Relayed update not applied: contract evicted before the merge ran" (event `evicted_during_relay`). A routed update request is then forwarded to other peers. A broadcast update is treated as one for a contract your node does not host. A "missing contract parameters" ERROR for a contract your node still holds, or for an update from your own app, is still a real problem and is still reported.

**Updates from your apps for a contract your node does not hold (since v0.2.179).** An app on your machine may update a contract your node has never fetched, or has evicted. Before v0.2.179 the node answered at once with an error like "originator missing contract code/params for <contract> ... retry the update", and the change was lost unless the app retried. Now the node fetches the contract, waits up to 15 seconds, then applies the update and sends it on as usual. The reply can take a few seconds longer. The log shows at INFO "update: originator has no contract code/params for this contract; fetching it from the target before applying". The app still gets the "retry the update" error if no fetch could start (one is running or ran recently, or the peer is gone), the fetch failed, it did not finish within 15 s, or the contract was evicted again before the update applied. Each case is logged at WARN, for example "update: could not get the contract before applying; asking the client to retry". A fetch still running after 15 s carries on, so a retry usually succeeds. There is nothing to configure.

**Damaged event log and failed app requests (since v0.2.170).** If the end of an event-log segment is corrupt or partly written, the node logs the WARN "corrupt or partial record detected at end of segment; truncating to last complete record" and carries on. If it cannot open a new segment, for example because the disk is full, it logs the ERROR "Failed rotating event log segment: ..." and keeps writing to the current file instead of crashing. Free up the disk if it is full. Separately, an app request that fails before its operation starts ("operation aborted before starting; retry request") is now released first, so a retry is handled as a new request instead of getting the same stale error.

**Damaged contract or delegate index (since v0.2.177).** Up to v0.2.176, one damaged entry in the contract index (or the delegate index) made the node discard that whole index at startup, with a WARN such as "Failed to load contract index from ReDb: ..." (or "Failed to load delegate index from ReDb: ..."). Every stored contract (or delegate) then looked missing. Since v0.2.177 the node loads the good entries and skips only damaged ones, with a WARN "Skipped corrupted contract index rows while loading the contract index" (or the delegate equivalent). `skipped=` gives the count, and `rows=` lists up to 16 as hex keys with their value sizes, then ", and N more". Only those items are unavailable. The entries are not deleted; storing the item again replaces them. If the warning keeps coming back, check the disk that holds your data directory.


### 11.7 An app loads, but parts of it are missing

Since v0.2.137 an app asset your node cannot serve comes back as a plain **404**
instead of a 500 carrying an operating-system error message in the page. That is
the correct answer to give a browser, and the response is explicitly not
cacheable (`Cache-Control: no-store`), so once the asset is available a normal
reload picks it up rather than a stale error sticking around. The trade-off is
that the browser can no longer tell you *why* it is missing.

Two quite different causes look identical from the browser, and are separated
only in the node's own log:

1. **The asset genuinely isn't there yet** — the app's contract hasn't finished
   synchronizing. Reload after a moment; the health check (§7) tells you whether
   the node is actually connected.
2. **The asset is there but unreadable** — wrong ownership or permissions on the
   webapp cache directory, or a damaged cache. In this case, and only this case,
   your node logs a warning naming the path:

   ```bash
   freenet service logs --err
   # or search the whole log for the affected area
   freenet service logs | grep -i webapp
   ```

   A permissions warning means the file exists and your node was refused it: fix
   ownership of the data directory (§6.1) and restart. If the cache itself looks
   damaged rather than mis-owned, `freenet service doctor` (§11.3) repairs a
   wedged install.

If no warning appears at all, treat it as case 1 and give the contract time to
arrive.

**Apps refused for size (since v0.2.161; limits raised and reasons shown since v0.2.162; entry limit raised in v0.2.172).** Your node puts size limits on the web apps it unpacks. It refuses an app whose archive is over 100 MiB compressed, unpacks to more than 256 MiB, contains a single file over 128 MiB, or holds more than 16384 files and folders. Before v0.2.172 the last limit was 4096. Some real sites have just over 4096, and nodes running v0.2.162 to v0.2.171 refused them with "the website has more than 4096 files and folders". If a site failed that way, update your node and reload. If the archive leaves out a folder that a file needs, your node creates that folder, and it counts toward the 16384 too. Since v0.2.172 the node also refuses any path more than 64 levels deep and any single path longer than 4096 bytes. The 100 MiB limit is unchanged. v0.2.161 used 48 MiB unpacked and 32 MiB per file, which refused some real media-heavy sites; if such a site would not load on v0.2.161, update. The node also refuses symbolic links, hard links, devices and other special entries, and any path that points outside the website. Only ordinary files and folders are allowed. When an app is refused, the node removes anything it had already unpacked. Separately, a JavaScript or HTML page larger than 16 MiB is not served: that request gets an error instead. These limits protect your disk and memory from a malicious app built to expand enormously. They cannot be changed. Since v0.2.162 the node keeps up to 512 MiB of unpacked apps on disk and unpacks at most 4 apps at a time. Another app opened while 4 are unpacking waits its turn instead of failing. Since v0.2.162 a refused app also tells you why. The browser shows an error that starts "failed unpacking contract: <key>:" followed by the reason. The node log shows the same reason after "web archive not unpacked:". Typical reasons are "the website unpacks to at least …, over this node's … limit for one website", "the website's file … is …, over this node's … limit for one file", "the website has more than 16384 files and folders", "… more than 64 levels deep, over this node's limit for one website", "… 4096 byte limit for one path" and "a website may hold only regular files and folders". Sizes are given in MiB, or in bytes when the size and the limit would round to the same MiB figure. A file found too large while a page is being served is still reported in bytes ("web archive entry … is … bytes, over the … byte limit"). A page over 16 MiB that is not served still logs bytes ("is larger than the … byte limit for rewritten pages"). Before v0.2.162 the browser showed only "failed unpacking contract: <key>". If the error has no reason after the key, the problem is on your machine (for example a full disk), not in the app; check the node log. If it does give a reason, waiting or reloading will not fix it. The app's publisher has to make the site smaller, usually by hosting large video, audio or images elsewhere and linking to them. For publishers: since v0.2.162 `fdev` warns when a website is over 10 MiB after compression and lists its three largest files. Its error for a site over the 50 MiB limit lists them too. Since v0.2.172 `fdev website publish` checks your site against the node limits before publishing. It refuses a site with more than 16384 files and folders ("<dir> has N files and folders (counting <dir> itself); Freenet nodes refuse …", suggesting you split it into several websites or combine small files). It also refuses links and other special entries, a path longer than 4096 bytes or more than 64 levels deep, a site over 256 MiB unpacked, and any single file over 128 MiB. It warns, but still publishes, when a site has more than 4096 files and folders, because nodes older than v0.2.172 refuse such a site until they update.

**Large apps load on first open (since v0.2.173).** The first time you open an app, your node fetches it from the network. Before v0.2.173 each browser request started its own fetch and gave up after 30 seconds, so a large app could never finish, and every reload started over. Now all requests for the same app share one download. It keeps going while data arrives, and gives up only after 30 seconds with no data or 10 minutes in total. One browser request waits up to 2 minutes. If the app is not ready by then, the browser gets the node's "try again" page and the download continues; reload to pick it up. Your node shares at most 64 such downloads at once. Past that, a request downloads on its own and stops when its 2-minute wait ends, so a reload starts over. There is nothing to configure. At debug level you may see "contract fetch already in flight; attaching to it". At info level, "shared contract fetches at capacity; fetching without sharing" means many apps are opening at once.

**App signature size (since v0.2.172).** Every web app carries a small metadata section that holds its signature. Since v0.2.172 your node accepts up to 64 KiB (65,536 bytes) of it. Before v0.2.172 the limit was 1 KB (1,024 bytes). That is too small for post-quantum signatures, which are several kilobytes each, so an older node refuses to load an app signed that way, with the error "Exceeded metadata size of 1kB: <N> bytes". If you see that message, update your node. Since v0.2.172 an app over the new limit is still refused, with "Exceeded metadata size limit of 65536 bytes: <N> bytes". Only the publisher can fix that. The limit cannot be changed. For publishers: since v0.2.172 packing a site refuses metadata over 64 KiB, so you find out before you publish.

**Seeing which peers a failed fetch asked (since v0.2.167).** When an app on your machine asks for a contract and your node gives up and answers "not found", the node now writes one INFO line: "GET client: NotFound, first hops tried". The line lists each attempt, up to 8, in the form `address@location(d=distance):outcome`. `distance` is how far that peer is from the contract on the ring. `outcome` is `not_found` if the peer answered that it did not have the contract, or `no_reply` if the peer timed out, the connection dropped or the send failed. `?` marks a value the node does not know. Attempts past the first 8 are shown as `, +N more`, and `hops_tried` gives the total. The line also shows the contract (`instance_id`) and its location (`key_loc`), your node's location (`own_loc`), the reason the search stopped (`cause`), and `suppressed_since_last`, the number of these lines skipped since the last one written. To keep the log small, the node writes at most 5 of these lines in a row, then at most one every 20 seconds. Fetches your node makes for its own internal work are not logged. Before v0.2.167 this list of peers was only logged at debug level. You will see these lines at the default `info` log level, and there is nothing to configure. They include other peers' IP addresses, so keep that in mind before you share your log. If every attempt shows `no_reply`, your node is probably having trouble reaching the network, so run the health check (§7). If they show `not_found`, the contract has probably not reached the network yet, or nobody is hosting it.

**Your node stops searching for a contract the network keeps reporting missing (since v0.2.177).** Some apps ask again and again for a contract nobody has published. Before v0.2.177 each request searched the whole network again, sometimes about once a minute for hours. Now your node counts a "not found" only when every peer it asked said it does not have the contract. Time-outs, dropped connections and having no peer to ask do not count. After 3 such misses for the same contract within 2 minutes, the node stops searching for it for a while. GET and SUBSCRIBE requests for it from apps or delegates on your machine then fail at once with "contract <id> not found: the network reported it missing recently, and this node will not search for it again for Ns". For a GET the log shows the INFO line "GET client: key reported NotFound recently; returning NotFound without searching". The first pause is about 10 seconds (8 to 12). A new miss after a pause ends doubles the next one, up to 4 minutes. The count resets after 8 minutes without a miss. An app that retries less than about once a minute never triggers a pause, and short retry loops still reach the network for the first two misses. Identical SUBSCRIBEs sent at the same moment share one search; the others may get "...the network reported it missing a moment ago". The pause covers every app on your node. It ends at once if the contract reaches your node by any route (your own PUT, a GET, an update or a subscription). Relayed requests and renewals of existing subscriptions are never affected. If a contract was published elsewhere just now, wait the seconds shown and retry. There is nothing to configure.


**Contract data no longer written to the log (since v0.2.175 and v0.2.176).** Before v0.2.175, some INFO, WARN and ERROR lines printed the full contents of an app's request, for example "Created new operation after detecting completed transaction", "unsupported contract request" and "Unexpected node response". The contract state or update data appeared as a long list of numbers, about four to five log bytes per data byte. One warning could also include an app's authentication token. Since v0.2.175 these lines show only the operation, the contract key and the size, for example `PUT key=... state_bytes=12345 subscribe=false` or `UPDATE key=... payload_bytes=512`. Since v0.2.176 the same applies at `debug` and `trace` level: contract states, updates, parameters, code and app requests show only their size and up to the first 8 bytes in hex, for example `<52311 bytes, 0x0a1b2c3d4e5f6071...>` (`<0 bytes>` when empty). Long error messages and disconnect reasons are cut after 256 characters and end with `... (<N bytes>)`. The INFO line "disconnecting cause: ..." now reads "disconnecting", with the reason in a `cause=` field. This cannot be turned off. If you kept logs from an older version, treat them as possibly holding app data and tokens, and check or delete them before you share them. Logs still include other peers' IP addresses.

**Large contracts load through relays (since v0.2.175).** When your app fetches a contract your node does not hold, the request often passes through other peers. Each relay gives up after 12 to 57 seconds. Before v0.2.175 a relay waited until it had the whole contract before passing any of it on, and that wait counted against the same limit. A 50 MB state at about 1 MB/s needs about 50 seconds per hop, so every relay gave up and your app saw "not found" even though the contract was on the network. Since v0.2.175 a relay passes data on as it arrives, so a large fetch is limited by connection speed. This works only on hops where the relay runs v0.2.175 or later and the peer it sends back to, nearer to you, accepts the newer reply format. Otherwise that hop keeps the old limit until those peers update. There is nothing to configure. If a large app still fails with "not found", retry: a retry may take a route through peers that have updated.

**Slow transfers are cut off (since v0.2.175).** Every incoming transfer, over UDP or QUIC, must now keep making progress. After a 30-second grace period it must keep a very low average pace, measured from its start: a quarter of the pace that would deliver it in 2 hours. That is the full transfer in about 8 hours, roughly 5.75 KB/s for the largest transfers. A brief slowdown does not end a transfer. One that falls behind is ended and its memory freed, so a peer cannot tie up your node by sending a few bytes at a time. The log shows "Stream assembly ended: the stream fell below its minimum progress rate" (or "... the transport ended it below its minimum progress rate"). An occasional warning is normal; a content lookup usually fetches the data again, often from another peer, but other operations may simply fail. If you see it constantly, your connection is probably very slow or overloaded. Check your bandwidth limits. There is no setting.

**Following a publish or update through your node (since v0.2.168).** When your node handles a PUT (an app publishing or updating a contract), it now writes one INFO line for each decision it makes. "PUT hop: forwarded" means your node passed the PUT on. The line shows the next peer's address (`next_hop`), that peer's and your own distance from the contract on the ring, and the remaining hop count (`htl`). "PUT hop: finalized here" means the PUT stopped at your node. The `reason` field says why, for example `terminus_guard`, `no_next_hop` or `htl_zero`. `replicate_to` and `replicate_sent` show whether a copy went out to another peer. On the node that started the PUT, "PUT summary-first: outcome" reports the first check made against a peer that may already hold the contract, for example `new_contract`, `probe_failed` or, since v0.2.174, `delta_too_large`, and whether the full state was sent next (`full_state_followed`). A node that answers such a check writes "PUT probe: answered from local state". Before v0.2.168 a relay logged its forward only at debug level, which release builds leave out. At the default `info` level the log therefore showed the PUT arriving and nothing after it, which looked as if the PUT never left your node. You will see these lines at the default `info` log level, and there is nothing to configure. A busy node writes more lines. If a single log statement goes past about 30 lines a second, the extra lines are dropped and counted in the logger's periodic summary line. Forwarded PUTs share one such statement, whether or not they stream. These lines include other peers' IP addresses (`next_hop`, `replicate_to`, `probed_peer`, `upstream`), so keep that in mind before you share your log.

**Poorly connected nodes pass PUTs on (since v0.2.172).** A PUT usually stops at a node that has no connected peer closer to the contract. When a node has only a few connections, that check means little. Before v0.2.172 such a node, for example one still joining the network, could keep the contract itself, and later lookups then failed to find it more often. Since v0.2.172 a node with fewer established connections than one third (rounded up) of the smaller of `min-number-of-connections` and `max-number-of-connections` passes the PUT on to the next peer chosen by its router instead. With the default settings that threshold is 9 connections. You will see "PUT hop: forwarded" with `hop_source="router_under_connected"` where you might have expected "PUT hop: finalized here". With telemetry on, these hops are counted as `put_underconnected_forward_total`. There is no setting for this. The threshold changes only if you set `max-number-of-connections` below `min-number-of-connections`, which lowers it.

**App file permissions (since v0.2.168).** When your node unpacks a web app, it ignores the file permissions stored in the app's archive. Folders are created with mode 0755 and files with 0644 (your umask may narrow these further). This means an app cannot put executable files on your disk, or leave folders behind that your node cannot read or delete. A path that starts with / or \ is refused on every platform, including Windows. The cache format changed in v0.2.168, so each app is unpacked once more the first time you open it after upgrading. That first load may take a little longer. Cache cleanup, both eviction and the clear before a re-unpack, now also removes read-only folders that older versions could leave behind. Before v0.2.168, an app like this could get stuck: the node could not evict it or replace it with a newer version, and old and new files could end up mixed. If the node cannot clear an app's old cached copy (for example because of a disk or ownership problem), loading fails with an error containing "Failed to clear cache dir:", and the same error is written to the node log. The app is not marked as bad, so the next load tries again. Fix the ownership of the data directory (§6.1) and reload.

### 11.8 An app still shows its old version after an update

App publishers can release a new version of an app at the same address. Before v0.2.146 your browser could keep its own copy of the app's main page, so an open tab, or even a normal reload, could keep running the old version, sometimes until you cleared the browser cache.

Since v0.2.146 your node tells the browser never to store an app's pages (`Cache-Control: no-store` on every HTML page under `/v1/contract/web/<key>/` and `/v2/contract/web/<key>/`). A normal reload now always fetches the current version of the page. There is nothing to configure.

If an app still looks partly old after a reload, the cause is most likely its scripts, styles or images. This change does not cover those, so your browser may still use a copy it saved earlier. Apps that give each new build's files new names are not affected. If you see this, do a hard reload (Ctrl+Shift+R, or Cmd+Shift+R on macOS) or clear the site's cached data for your node's address. If the page itself is still old after a normal reload, your node may not have received the update yet. Wait a moment and reload again.

### 11.9 Changes you make in an app don't reach other people

When you change something in an app, such as posting a message, your node applies it and sends it on to peers that follow that app's contract. Before v0.2.157, a change the node decided not to send, or failed to send, showed up only in debug-level log lines that release builds leave out. Since v0.2.157 the node counts what happened to each change and, once a minute when there was any activity, logs an INFO line `update_propagation_summary`, then an `update_propagation_summary contract detail` line for each of the 8 busiest contracts and one `update_propagation_summary …and N other contract(s)` line for the rest:

```bash
freenet service logs | grep update_propagation_summary
```

- `client_originated` is how many changes your apps made; `sent_delta` and `sent_full` are how many were handed on for sending. If `client_originated` stays above 0 while both stay at 0 for several minutes in a row, your changes are not leaving your node.
- The `skip_*`, `send_failed` and `fanout_event_dropped` counts say why something was not sent.
- The `wire_*` counts show what happened after sending began: `wire_send_failed`, `wire_stream_failed` or `wire_stream_egress_abandoned` mean a send or large transfer did not complete. A very low `total-bandwidth-limit` (§6.2) can contribute to `wire_stream_egress_abandoned`.

A single minute with targets but no sends is not a fault: the node can hold a send while another transfer to the same peer runs. There is no warning and nothing to configure; include a few of these lines when you report a problem (§12). With telemetry on, the same counts go to the project dashboard as numbers only, never contract content.

**Fast-changing contracts are rate-limited instead of frozen (since v0.2.158).** Before v0.2.158, if a spot check decided a contract's merge did not settle, your node stopped passing on that contract's updates for a while, longer each time, and the check could be wrong, so a healthy contract could stop updating for no visible reason. Since v0.2.158 that check is only counted for diagnostics. Instead each contract gets a merge budget: up to 600 updates in a burst, refilling at one every 50 ms (about 20 per second). Once it is used up, updates arriving from other peers holding the contract are dropped, and at most once a minute per contract the node logs at INFO "Broadcasts for a contract dropped: over this node's per-contract merge budget" (`event="contract_merge_budget_exceeded"`, with the contract id). The dashboard's UPDATE row has two new tiles: "Merge-budget-dropped" (non-zero means some contract changes faster than a healthy one does, usually because its merge never settles) and "Merge-budget-unmetered", which should stay 0 (otherwise the node tracks more than 16,384 active contracts and some are not rate-limited). With OpenTelemetry on, these are `freenet.contract.updates` with `result=merge_budget_dropped` / `merge_budget_unmetered`, and spot-check hits are `freenet.contract.broken_invariant.detections`. There is nothing to configure.

**Each contract's outgoing updates have a byte budget (since v0.2.171; rate tied to your upload limit since v0.2.175).** Your node limits how much update traffic it sends for any one contract. Each contract can send a burst, then is paced to a steady rate. Since v0.2.175 that rate is 2% of your node's total upload limit, but at least 4 KiB/s and at most 32 KiB/s. On an ordinary peer with the default 1 MB/s limit that is about 20,000 bytes per second. A node with no total limit gets 32 KiB/s per contract: gateways, hosted nodes, nodes with `total-bandwidth-limit = 0`, and peers that set only `bandwidth-limit`. On a very low limit a contract never gets more than 20% of your limit, and never less than 512 bytes per second. Before v0.2.175 the rate was a flat 4 KiB/s for everyone, and a contract that had used up its budget could take hours to catch up. Now it takes well under an hour on a default node. The burst is 64 MiB with no total limit. With a limit set, it is 100 seconds of your limit, at most 64 MiB, and never less than 512 seconds of the contract's rate (2 MiB at 4 KiB/s, smaller on very low limits, so the burst shrinks in proportion). A contract over its budget does not lose updates. They are held back and sent as the budget refills, and a newer update can replace one still waiting. Since v0.2.179 small updates are an exception. While a contract is over its budget, an update whose state is 4 KiB or less when queued can still go out. These go one at a time per contract and draw on a separate small allowance: a 64 KiB burst that refills at 512 bytes per second. When that runs out, small updates wait like the others. Before v0.2.179 every update waited, so a small change such as a deleted message, sent right after a large state, could wait for the whole debt to clear (about 20 minutes for a 5 MB state on a 100 KB/s uplink). Large updates are paced as before. If a send turns out bigger than 4 KiB on the wire, the excess counts against the main budget and the contract's small allowance is used up until it refills. Before v0.2.171, one contract with a never-settling merge, or an app republishing a multi-megabyte state again and again, could use most of your upload. Normal apps such as chat rooms stay well inside the budget. The limit is per contract, so many busy contracts paced at once can together use most of your upload; around 50 is enough on a default node. To keep Freenet's total use down, set `total-bandwidth-limit`. There is no separate setting and no switch to turn it off, for the budget or for the small-update exception. At INFO, the update-propagation summary adds a line "update_propagation_summary budget" when broadcasts were held back; its `budget_deferred` counts how many times a contract started being held back. Rarely you may see "Broadcast budget table saturated with active/indebted contracts": the node is tracking more than 4,096 busy contracts and paces the extra ones in one shared budget. No action is needed. If it keeps appearing, report it with your logs.

**Large contract updates use bounded memory (since v0.2.160).** Before v0.2.160, when your node passed on an update to a contract whose state is several megabytes, it prepared the copies for subscribers and peers side by side. Up to about a dozen copies could be in memory at once, so a node hosting a big, busy contract could see sudden memory jumps or be killed for running out of memory. Since v0.2.160, every update to a state of 4 MiB or more waits in the node's large-transfer queue, and the node sends at most 2 such copies at a time across all contracts. Contracts under 4 MiB are not affected. A contract this large with many subscribers may take a little longer to reach all of them. There is nothing to configure.

**Large transfers failing after a few days of uptime (fixed in v0.2.160 and v0.2.161).** Before v0.2.160, a node running for several days could stop delivering its large messages to peers over the UDP transport: large contract states, uploads, and anything sent in chunks. Pairs whose data went over QUIC were not affected. The messages were dropped with no error on either side, so gets, puts and updates of large contracts failed or timed out while small ones worked. A restart cleared it for a few more days. Since v0.2.160 the receiving peer no longer mistakes these transfers for another kind of stream. **A second cause is fixed in v0.2.161.** Every large transfer carries a number that identifies it on its connection. Before v0.2.161, each worker thread inside the node took these numbers from its own range, and the node keeps creating new threads. After long uptime, an old thread's range could run into a newer thread's range, so two transfers on the same connection could get the same number. The receiving peer then dropped the second transfer as already finished, again with no error on either side. Since v0.2.161 the whole node takes these numbers from one shared counter, so a number is not reused until about two billion transfers have been sent. There is nothing to configure, and older peers read the transfers the same way. If large transfers still fail on a long-running node, first make sure it runs v0.2.161 or later, then capture a report (§10) and ask for help (§12).

**Answering GET requests uses bounded memory (since v0.2.164).** When another peer asks your node for a large contract, your node copies the contract's state (and sometimes its code) into memory. The copy stays there until it has been sent at that peer's connection speed. Before v0.2.164 nothing limited how many of these copies could pile up. Many peers fetching large contracts, or a slow peer fetching repeatedly, could make memory climb until the node was killed. Since v0.2.164 the node holds at most one sixteenth of its memory limit for these large GET responses, but never less than 64 MiB and never more than 512 MiB. If the node cannot read its memory limit, it assumes 1 GiB. One source can hold at most a quarter of that. A source is one IPv4 address or one IPv6 /64, so peers behind the same address share one allowance. The last quarter is kept for sources that have nothing waiting. Peers fetching the same version of a contract at the same time share one copy. A response too large for the limit can still be sent, up to 128 MiB, but only to a peer that has nothing else waiting, and only one at a time. That way even a maximum-size contract can always be served. Small GET responses and other traffic (PUT, UPDATE, broadcasts) are not counted against this limit. When a response does not fit, your node does not send it, and the requester sees "not found" and tries another peer. Your log then shows a warning like "GET response of … bytes for … to … refused: …". Occasional refusals under heavy load are normal. If you export OpenTelemetry metrics, `freenet.get.outbound_budget_refusals` counts them. There is nothing to configure.

**Your node checks that your own changes arrived (since v0.2.164).** Before v0.2.164, once your node handed a change on for sending, it assumed the peer had it. If the send was lost on the way, peers that host the same contract could stay behind for days with no error anywhere, and a restart did not help. Since v0.2.164, about 5 seconds after a change made by one of your apps, your node asks each peer it sent the change to (up to 32) whether it now has that state. A peer that is behind gets the missing part again. If it is still behind 5 seconds later, the node sends it the whole contract state. The node sends at most one such full copy at a time. It never sends full copies to the same peer for the same contract less than a minute apart. If a peer has not moved since its last full copy, it waits 10 minutes. A peer whose full copy failed is skipped for a while, up to a day after repeated failures. This adds a few small requests per change and sometimes one full-state transfer. There is nothing to configure. When there was any checking in the last minute, the node also logs an INFO line `update_propagation_summary verify`. In it, `verify_peer_converged` counts peers that had your change, `verify_peer_stale` counts peers that were behind, and `verify_forced_full_sent` / `verify_forced_delivered` count full copies sent and confirmed. `verify_peer_stale` going up now and then is normal. If `verify_peer_stale_confirm` keeps rising while `verify_forced_delivered` stays at 0, your changes are not getting through to some peers. Include a few of these lines when you ask for help (§12).

**Fewer duplicate copies of each update (since v0.2.170).** Between peers that both run v0.2.170 or later, your node sends the full update only along a small tree of peers. The others get a short offer and fetch the state only if they still lack it. Older peers, or peers of unknown version, still get the full update at once. This cuts upload traffic on busy contracts; some peers may get a change slightly later. There is nothing to configure. When offers replaced full sends in the last minute, the node logs `update_propagation_summary plumtree` with `skip_lazy_offered` and `window_s`. A non-zero count is normal and does not mean updates were lost.

**GET replies for the wrong contract are not hosted (since v0.2.165).** When your node fetches a contract from a peer, it now hosts the reply only if the reply names the contract it asked for. It treats the reply as evidence that the peer holds the contract only if your node accepted the state. Before v0.2.165, a reply whose state your node had rejected, or a reply for a different contract, could still count as proof that the peer held the contract. A reply for the wrong contract could also end up in your node's hosting storage. Now a mismatched reply is dropped, and the node logs a WARN line: "get: reply does not match the requested contract; not hosting it (logged at doubling counts)". To keep the log small, the line appears only on the 1st, 2nd, 4th, 8th, ... occurrence. Each line has a `seen` field, which is the total count since the node started, across all peers. An occasional line is harmless. If the count climbs quickly, some peer is sending bad replies, but the line does not say which one. There is nothing to configure.

**A node holding a contract now serves it even when the request has no hops left (since v0.2.167).** Each GET request carries a hop limit. Before v0.2.167, a request that reached a node with no hops left was answered "not found", even if that node held the contract. Apps could then sometimes fail to load a contract that was on the network. Since v0.2.167 such a node sends its copy. That can be a copy it keeps for itself, or a copy it holds only because it still receives updates for it. A request with no hops left is still not passed on to another peer. Your log may show the INFO line "GET relay: HTL exhausted — serving local fallback"; this is normal. The WARN "GET relay: HTL exhausted — sending NotFound upstream" now means your node really had no copy. There is nothing to configure.

**Stalled GETs fail over to another peer sooner (since v0.2.172).** A GET (loading a contract) can pass through several peers before it reaches one that holds the contract. Before v0.2.172, each of those peers waited up to 60 seconds for an answer from the next one, the same limit your own node uses. So if a peer further along stopped answering, your node usually got nothing back until its own 60 seconds ran out, and the GET failed with no time left to try elsewhere. Since v0.2.172, a peer passing on a GET waits a shorter time that depends on how many hops are still left: 12 seconds plus 5 seconds per remaining hop, and never more than 57 seconds. Each peer further along the path therefore gives up before the peer that asked it. A peer with less than about 5 seconds of its wait left does not pass the request on. When a peer has to fetch a contract's code from the neighbor that just answered it, that fetch now waits at most 10 seconds. A stalled path now reports failure early enough for the earlier peers, and your own node, to try a different peer within your node's 60-second limit, so contracts should load more reliably. When a peer is given up on only because this time ran out, the failure is not counted against that peer. Your log may show messages such as "FetchCode(...) to ... skipped: relay budget exhausted" or "... exceeded relay deadline". They mean a slow peer was given up on so the GET could try another route. There is nothing to configure.

## 12. Getting Help

1. **Generate a diagnostic report first** (§10) — it answers 90% of the
   questions a helper would ask.
2. **Matrix chat:** `#freenet-locutus:matrix.org` — the developers are active
   here. (Not `#freenet:matrix.org`; older documentation linked that room by
   mistake.)
3. **GitHub issues:** <https://github.com/freenet/freenet-core/issues> — for
   reproducible bugs. Include your report reference, `freenet --version`
   output, OS, and what the self-check showed.
4. **freenet.org** — links to current docs, FAQ, and community channels.

<div class="page-break"></div>

# Part VI — Upgrading

## 13. How Auto-Update Works

> **Staying current is no longer optional** (v0.2.133). Freenet ships releases
> frequently — sometimes several a day — and peers are expected to converge on
> new releases within hours. The network enforces a `min-compatible-version`
> floor **as a hard gate at the transport handshake**: once a node drops below
> the floor, every peer refuses its connections and it is cut off. The
> supervised auto-update pipeline below is what keeps that from ever happening
> to you.
>
> **The floor rose to v0.2.157 in v0.2.172.** Since v0.2.172, nodes refuse connections from any peer running v0.2.156 or older. (Before that the floor was v0.2.122, set in v0.2.143 to shut out v0.2.120 and v0.2.121, which cannot update themselves.) v0.2.157 is the first release that understands the newer message format the network needs before Freenet 1.0. If your node runs under the service or the macOS app, it updates itself and you do not need to do anything. A node on v0.2.122 to v0.2.156 that a peer refuses finds out it is below the floor and starts its normal auto-update. Nodes on v0.2.120 or v0.2.121 still cannot update themselves and must be updated by hand once (§14). So must any node with nothing to update it, for example one installed with `FREENET_NO_SERVICE=1`, the bare Nix `packages.freenet`, a binary you start by hand, or a Docker container pinned to an old version tag. Until then it is cut off from v0.2.172 and later peers. Run `freenet --version`: if it prints 0.2.156 or lower, update now. Official release builds have no setting to lower the floor.

Freenet releases frequently, and the update system is designed so a supervised
node **keeps itself current with zero attention from you** — while protecting
you from a bad release. The pipeline:

1. **Detection.** The running node notices a new official release and exits
   with code **42** ("update me"). It never overwrites itself while running.
2. **Download & verify.** Since v0.2.143 the node **downloads the release
   before it exits 42**, while it is still serving, into a cache under its
   state directory (it keeps retrying for up to two hours, resuming a partial
   download). The supervisor then catches exit 42 and runs `freenet update`,
   which installs from that cache — or downloads the release itself if the
   cache is missing or fails any check. Either way the release is checked
   against its `SHA256SUMS.txt` manifest, and **the manifest's signature
   is verified against public keys baked into your binary** — a cached download
   gets exactly the same checks as a fresh one. An artifact that
   fails verification is never installed. *Why the move:* the install step
   runs inside a short shutdown time limit, and on a slow connection the old
   in-limit download could be killed part-way, restart the old version, and
   repeat forever. Only a node already on v0.2.143 or later gets this; one on an
   older release updates the old way one last time.

   **Release signatures are mandatory (since v0.2.171).** `freenet update` and
   auto-update now refuse any release that does not publish
   `SHA256SUMS.txt.sig`, and log "Release is missing SHA256SUMS.txt.sig but a
   release signature is required; refusing to install." Before v0.2.171 such a
   release was installed with only a warning. A signature that does not verify
   was already refused. Your node keeps running its current version. A missing
   signature is treated as temporary (for example, files still uploading) and
   is retried after the normal cooldown. It does not count as a failed install
   and does not block that version. There is nothing to configure.

   **Post-quantum release signatures (since v0.2.172).** Since v0.2.172, `freenet update`, auto-update and the Windows setup wizard's fdev download check a second signature file, `SHA256SUMS.txt.sigset`. It holds two signatures over the checksum manifest, one Ed25519 and one ML-DSA-87 (post-quantum). The node installs an update only if both verify against a key set built into the binary. The older `SHA256SUMS.txt.sig` is still published for nodes older than v0.2.172 and for `install.sh` / `install.ps1`, but v0.2.172 and later no longer rely on it. When you run `freenet update` yourself, a successful check prints "Verified release signature (Ed25519 + ML-DSA-87, release key set)." Auto-update runs quietly and does not print this line. If a release has no `.sigset`, the node logs "Release is missing SHA256SUMS.txt.sigset but a release signature is required; refusing to install." It keeps running its current version and tries again after the normal cooldown. As with the v0.2.171 rule, this does not count as a failed install. A signature set that does not verify is refused with "Release signature verification failed: ... The checksum manifest may be corrupted or tampered with; refusing to install." The warning "Release manifest verified by the offline RECOVERY key set" means the release was signed with Freenet's offline backup keys, and the update is still trusted. There is nothing to configure. On v0.2.171, the message names `SHA256SUMS.txt.sig` instead.

   **Updates behind a corporate proxy (since v0.2.172).** Since v0.2.172, `freenet update`, auto-update and update pre-staging trust your operating system's certificate store as well as Freenet's bundled certificates, the same way `freenet service report` does. On a network where an administrator inspects HTTPS through a proxy whose certificate is installed on the machine, updates now work. Before v0.2.172 they kept failing there. This is safe because a release is checked by its required Ed25519 signature and SHA-256 checksum, not by TLS alone, so a tampered download is refused whatever certificate the connection used. One side effect is that any certificate authority in your OS store can read update traffic. If an update fetch still fails with a certificate error, the error now ends with a note such as "12 of 140 OS trust store certificates added". If it says "N of M certificates from <path> added, in place of the OS trust store", `SSL_CERT_FILE` or `SSL_CERT_DIR` has replaced your system store; check that it contains your proxy's certificate, or unset the variable. If it says "loading the OS trust store panicked; used bundled roots only", the system store could not be read. HTTPS update downloads also refuse some redirects: a redirect to plain HTTP, a redirect that carries a username or password, a redirect from GitHub to any host other than github.com, *.github.com or *.githubusercontent.com, a redirect from any other host to a different host or port, and any chain of more than 10 redirects. There is nothing to configure.
3. **Swap & restart.** The verified binary replaces the old one (which is kept
   as the known-good fallback) and the service restarts on the new version.
4. **Probation.** For a short period after an update the node is "on
   probation": crashes are counted.
5. **Automatic rollback.** If the new version crash-loops during probation, the
   updater **restores the previous known-good binary**, pins the bad version as
   known-bad on this node (so it won't be retried), and restarts. This works
   even with no network connection.

You can watch all of this happen in `freenet service logs` — a healthy update
shows an exit-42, an update run, and a restart on the new version.

**When the safety net itself fails, the updater now says so** (v0.2.135). Steps
4 and 5 above depend on two things that can quietly go wrong: saving the
known-good binary before the swap, and arming the probation marker after it.
Either one failing used to be silent — the update landed, everything looked
normal, and rollback protection was simply *off*. Both now print a warning:

```
Freenet: failed to snapshot the known-good binary for crash-loop rollback: …
PROCEEDING WITHOUT ROLLBACK PROTECTION for this update — if this version
crash-loops it will NOT be auto-reverted. Check the permissions and free space
on the Freenet state directory.
```

```
Freenet: installed the update but FAILED TO ARM crash-loop rollback protection: …
If this version crash-loops it will NOT be auto-reverted. Check the permissions
and free space on the Freenet state directory.
```

Both point at the same two causes: **permissions** on the Freenet state
directory, or **free disk space**. Fix whichever applies and run
`freenet update --force` to redo the update with protection in place.

Note that `--quiet` does **not** suppress these. The flag means "be less
chatty", never "stop recording safety events" — a suppressed warning here is
exactly the case where you would never learn that the net was missing until a
release crash-looped with nothing to roll back to.

**The end of probation now announces itself, accurately (v0.2.136).** When the
probation window closes the node prints what actually happened, and each
possible outcome gets its own wording rather than a line shared between two of
them — because the two facts you would act on (did this version pass, and is
rollback still available?) differ between outcomes, so a shared line is wrong
for at least one of them.

The same release fixed something worth knowing about, because it is an
unusually neat failure. The announcement used to be printed with a call that
*panics* if the write fails — which it can, when the supervisor's reader has
already gone away. A panic on a worker thread would exit the node non-zero; a
non-zero exit during probation is scored as a crash; and three crashes roll the
node back. So the announcement that an update had **succeeded** could itself
have caused the rollback it was reporting as no longer necessary. It now writes
that line without being able to take the process down.

**A quick manual update keeps its rollback protection (since v0.2.175).** Each update writes a probation marker, and that marker is what lets the node roll back a version that crash-loops. Before v0.2.175, if you installed a new version (for example with `freenet update`) while the old node had run for less than 60 seconds, the old process deleted the new version's marker when its 60-second health timer fired. The new version then ran with no automatic rollback, and nothing warned you. Since v0.2.175 the node records when it started. It keeps a marker for another version installed at or after that time, and prints: "Freenet 0.2.NNN: left the post-update probation marker for 0.2.MMM in place; it was installed after this process started, so it protects the binary that replaced this one (#6739)." This is expected and needs no action. A kept marker still expires after its normal 1 hour. If the start time is unknown, the marker is cleared as before. The fix works only when the version being replaced is v0.2.175 or later.

**A crash of the old process no longer counts against the new version (since v0.2.175, Linux systemd service).** Say you install a new binary by hand while the node is running, and the old process then crashes or stops with an error. Before v0.2.175, the update check after the stop counted that crash against the new version's probation. A few of those could roll back a good release and mark it known-bad. Now, when systemd starts the node, it writes `running_node.json` to its update-state directory, recording the running version and its start time. The crash is not counted when the process that stopped was a different version from the one on probation and started before that version was installed. The journal (`freenet service logs`) then shows "Freenet: the node that stopped (status …) is recorded as 0.2.X, started before 0.2.Y was installed; not counting this stop against 0.2.Y's post-update probation." Crashes of the new version still count. With no record, the crash counts as before. This works only when the node that was running is v0.2.175 or later. If you see "could not record the running version for the update run …" at startup, check permissions and free space on the Freenet state directory.

**Probation ends an hour after the update, even if the marker stays on disk (since v0.2.175).** Before v0.2.175, an old probation marker could stay on disk, for example when the updated node stopped for a reason that is not a crash, such as exit 46. The Windows tray app and the macOS menu-bar app then kept running `freenet update` after every non-graceful exit, long after the update. Since v0.2.175 those apps ignore a marker more than an hour old. The `freenet update` run after a stop removes a marker that is more than an hour old or that names a different version, whatever the stop reason. If the clock is wrong, probation can last longer. A marker dated up to a day ahead of the clock keeps its install time, so probation can last up to about 25 hours. A marker dated more than a day ahead, for example after the clock reset to 1970, is re-dated to now and keeps its crash count. There is nothing to configure.

**When an update cannot be downloaded, the node stays up (since v0.2.149).** Before this, a node that could not fetch a new release (GitHub slow, throttled or blocked) looped: it exited 42, the download failed, it restarted on the old version, saw the same release and exited again, every few minutes. Now a failed download puts that release on a cooldown and the node keeps serving on its current version:

- The cooldown is about 1 hour after the first failure and about 2 hours after the second (each ±20%).
- After the third failure in a row, the node exits 42 anyway so that `freenet update` can try its own download. It also exits at once if it cannot record the failure.
- Failures more than two days old stop counting.

There is also a hard limit of 320 MiB of release downloads per node in any 24 hours. If that budget runs out, the release is held, without counting as a failure, until the budget resets; the log shows "Update deferred: the download budget is spent", and `freenet update --force` overrides the hold.

`freenet service report` shows the current state, for example "Update to 0.2.NNN failed 2 time(s) in a row (next attempt in 95 min). Last error: …", and the log shows "Staying on the current version and trying the update again after a cooldown". A node a few hours behind the latest release while that line keeps appearing is working as intended. If it persists, check that the node can reach github.com.

**A node that cannot join checks for an update sooner (since v0.2.166).** If your node has no connections at all, and three bootstrap rounds in a row have failed (each round tries every gateway it knows), it checks GitHub right away, unless a check already ran in the last hour (the startup check counts). Before v0.2.166 it waited for its next scheduled check, which could be several hours away. This matters when the network has moved to a release your node can no longer talk to: the node can now find that release, and stage it the same way as any other update, without waiting for the next scheduled check, which can be up to about 7.5 hours away. The log shows "No connection after repeated gateway handshake failures: checking GitHub" at INFO, then either "Handshake-failure check: newer version on GitHub, triggering auto-update" (INFO) or, if that version is pinned bad after a rollback or held back by this machine's install gate, "Handshake-failure check: newer version is locally blocked; not triggering auto-update" (WARN). The check runs at most once an hour while the node stays disconnected. The hourly limit is kept in memory and resets when the node restarts. The check is skipped while a release is on its download cooldown, and a skipped check does not use up the hour. It is also skipped when it would use a LOCKED-OUT node's once-a-day retry, because the node is probably offline and that retry would be wasted. There is no setting for this check. It is off whenever auto-update is off (`--disable-auto-update`, or a dev/dirty build).

**`--disable-auto-update` now also covers the update after the node stops (since v0.2.175).** The systemd service, the macOS command-line service, the Nix wrapper and the Docker image run `freenet update` each time the node exits. Before v0.2.175 that run did not know the node was started with `--disable-auto-update`, so it could still install a new release on a node you had opted out. Since v0.2.175, once such a node holds its client API port, it writes a record to `auto_update_opt_out.json` in the updater state directory (next to the rollback state), naming the binary it applies to. A dev/dirty build is recorded the same way. The update run after the node stops then installs nothing. It prints "Freenet X: auto-update is disabled for this binary (it was started with --disable-auto-update), so the update run after the node stopped installs nothing. Run `freenet update` yourself to update it (#6664)." On a modified build the bracket reads "it was started with --disable-auto-update or is a modified build". It also logs `Post-exit update skipped: auto-update is disabled on this node (#6664)` at WARN, and exits as "already up to date", so the supervisor simply restarts the node. A crash-loop rollback still happens, because restoring the previous binary is not an update. A `freenet update` you run yourself, the tray app's "Check for Updates", and `freenet update --force` ignore the record. To turn auto-update back on, start the node without the flag; that removes the entry, even if the start then fails. A missing or unreadable record counts as "not opted out". If a stale record ever holds a node back, delete `auto_update_opt_out.json`.

**Leftover backup files (since v0.2.170).** On Linux and macOS the updater swaps in the new binary with one atomic rename and no longer leaves a `freenet.old` file. On Windows, if the old `freenet.old` backup is locked (for example by antivirus), the updater moves the previous binary to a unique name such as `freenet.old.<pid>` instead of failing. These backups can restore an interrupted update, so delete leftover `freenet.old*` files only once the node runs normally on the new version.

## 14. Updating Manually

### 14.1 Commands

```bash
$ freenet update --check    # just tell me; change nothing
$ freenet update            # download, verify, install the latest release
$ freenet update --force    # reinstall even if already on the latest
$ freenet update --quiet    # no interactive output (for scripts)
```

After a manual update, restart the service (`freenet service restart`) and run
self-check steps 1–4.

### 14.2 After a bad update <span class="badge badge-upd">UPDATED</span>

Normally you do nothing: automatic rollback (§13 step 5) handles a
crash-looping release, and the node then simply skips that version. When a fixed
release ships, update as usual — `freenet update --force` if the fixed release
reuses a version number the node has pinned as known-bad.

**First check whether rollback protection was actually armed.** Since v0.2.135
the updater warns when it could not snapshot the known-good binary, or could not
arm the probation marker (§13). If you see either warning in
`freenet service logs`, automatic rollback is *not* available for that update and
a crash-looping version will keep crash-looping. Recover by hand:

1. Fix the cause the warning names — permissions or free space on the state
   directory.
2. Reinstall a known-good version: `freenet update --force`, or install a
   specific release with `FREENET_VERSION=<version>` via the installer (§2.2).
3. Restart and run self-check steps 1–4.

**If auto-update says it is LOCKED OUT.** After **three consecutive failed
update attempts**, the node stops trying and logs a warning that begins
*"Auto-update is LOCKED OUT"*, naming the state directory it is using. Earlier
editions of this manual did not document this lockout at all — they should
have, because until v0.2.140 it was **permanent**: a node that ran stably and
never restarted would never ask again, and would drift below the network's
compatibility floor (§7 step 7) with nothing more than one log line to show
for it.

Since **v0.2.140** the lockout expires: a locked-out node retries **at most once
a day**, so once whatever broke its installs is fixed, it recovers by itself.
Since v0.2.149 that daily retry also waits for any download cooldown and for the
download budget to reset (§13). Since v0.2.157 the daily retry is used up only
when a check actually runs: the node claims it after its short random startup
delay, so a node that crashes during the delay keeps it for the next start. If
it is not available when the delay ends, the log shows "Startup update check
skipped: <reason>. Run `freenet update` to update now." To
update immediately and reset the counter, run `freenet update` yourself. If
updates keep failing, the most common cause is a binary path that the service
account cannot write to — for example, a hand-installed binary the service user
doesn't own. (On NixOS, see the `STATE_DIRECTORY` note in §2.7.)

**Lockout files the node cannot write (fixed in v0.2.174).** The lockout keeps its state in two small files in the update state directory: `update_failures` (the failure count) and `update_lockout_retry` (when the daily retry was last used). If either file was read-only or owned by another user, which can happen for example after running `freenet update` as root, older versions could not update it. The failure count stopped going up, so the node never locked out and kept retrying a broken install. A node already locked out had every daily retry refused, so it could stay locked out for good. Since v0.2.174 the node replaces such a file instead of editing it, as long as the service account can write to the directory. A file owned by another user in a sticky directory such as /tmp still cannot be replaced. If the node still cannot write the file, the log shows a WARN: "Could not record the update failure count: the lockout cannot engage until the counter file is writable" or "Could not record the lockout retry, so this attempt is refused". To fix either, give the state directory and its files back to the service user (for example `chown -R <service-user> <state dir>`), or delete the named file. Deleting it also resets that count or retry stamp.

**A crash-looping node can update itself on Windows and macOS (since v0.2.157).** A node that crashes at every start never gets far enough to check for updates. Now the Windows tray app or macOS menu-bar app runs `freenet update` itself after 3, 6, 12, 24 and 48 crashes in a row, during the wait before the next restart, stopping each attempt after 10 minutes (the tray shows "Checking for updates..."). The log shows "N consecutive failures; checking for an update before relaunching...", then "Update installed after a crash loop, restarting wrapper...", "Bundle update staged after a crash loop; exiting for updater" (macOS app bundle), "No update installed; continuing the backoff", or "Update did not finish within 600s; stopped it." followed by "Nothing installed, continuing the backoff" or "The binary had already been replaced, restarting wrapper...". It is not tried after exit 43 (another Freenet node holds the port), exit 47 (another program holds the port), a crash during update probation (rollback handles that) or an exit 42. On a locked-out node it uses the daily retry, logging "N consecutive failures; update check skipped: &lt;reason&gt;" if that is spent. An attempt stopped mid-replacement puts the old binary back. After 50 crashes in a row the wrapper still gives up. Linux systemd nodes are not affected.

**Port-conflict loops check for updates too (since v0.2.181, Windows tray app, macOS menu-bar app and macOS command-line service).** Sometimes the node keeps failing because its port is "already in use" and reaping the orphan does not free it. Before v0.2.181 the wrapper never checked for an update here. It retried until it gave up after 50 failures, so a release that fixed the problem could not install itself. Since v0.2.181 it runs `freenet update` after 3, 6, 12, 24 and 48 failures in a row. Each failure is 3 reap attempts plus a backoff, so the checks come at about the 12th, 24th, 48th, 96th and 192nd launch. These checks never count as a crash during update probation and never cause a rollback. `--disable-auto-update` and the download limits still apply. The tray/menu-bar log shows "N consecutive failures; checking for an update before relaunching...". The macOS command-line service log shows "N consecutive port-conflict failures; checking for an update before backing off..." and, if a new version was installed, "Update installed during port-conflict loop; restarting...". Also, the macOS command-line service no longer drops back to a 10-second wait after each round of reap attempts. The wait doubles up to 5 minutes, as for other failures. There is nothing to configure.

### 14.3 Keeping an *unsupervised* node current

A node you run by hand (`freenet network` in a terminal, or installed with
`FREENET_NO_SERVICE=1`) will detect an update, print that it needs one, and
exit — and then nothing restarts it. Your choices:

- run `freenet update` yourself when prompted in the logs, then start the node
  again; or
- (better) convert to a supervised install once: `freenet service install`.

## 15. Upgrading *Yourself*: as you advance

The manual's growth path (About This Manual) mirrors a real progression:

1. **Newcomer → Everyday user:** make the self-check (Part IV, steps 1–3) a
   monthly habit; learn to read `freenet service logs`.
2. **Everyday user → Operator:** learn `service doctor`, diagnostic reports,
   and the update pipeline; skim your config (§6) so defaults are choices, not
   accidents.
3. **Operator → Power user:** take control of secrets (§16) and resource
   budgets (§17); consider running a gateway (§6.4).
4. **Power user → Developer:** install `fdev` and work through the developer
   guide (§18) and the freenet-ping example app.

Each new manual revision highlights what's changed (badges + Appendix E), so
re-skimming the manual after an upgrade shows you exactly which capabilities
are new since you last read it — your growth chart and the software's, on the
same page.

<div class="page-break"></div>

# Part VII — Advancing: Power Use

## 16. Secrets: Protecting Your Keys and Private Data <span class="badge badge-upd">UPDATED</span>

Delegates keep your private data (identity keys, chat-room keys, credentials)
**encrypted at rest** on your node. The design in one paragraph: every secret is
encrypted with a per-delegate key (DEK), and every DEK is derived from a single
master **Key Encryption Key (KEK)** held in a pluggable backend. Manage it with
the `freenet secrets` commands:

| Command | Purpose | Node state |
|---|---|---|
| `freenet secrets kek-status` | Show the active KEK backend, the KEK fingerprint (never the key itself) and whether it matches the stored secrets (`matches`, `unverified` or `MISMATCH`, since v0.2.172). | any |
| `freenet secrets provision` | Choose a KEK backend **before first start** — e.g. opt into the OS keyring. | before first run |
| `freenet secrets kek-init` / `kek-migrate` | Set up a KEK backend, or move the KEK between backends. | **stopped** |
| `freenet secrets kek-reset` | Accept the current KEK after the old one is lost; quarantines secrets it cannot decrypt (since v0.2.172). | **stopped** |
| `freenet secrets kek-rotate` | Present, but not implemented yet: always stops with an error (#4137). | — |
| `freenet secrets migrate` | Move the KEK between backends (`file` ↔ `keyring` ↔ `systemd`). | **stopped** |
| `freenet secrets snapshots` | List per-secret backup history (metadata only — never plaintext). | any |
| `freenet secrets restore` | Roll a secret back to an earlier snapshot (the current value is snapshotted first, so this is reversible). | **stopped** |
| `freenet secrets export` | Pack a scope's secrets into one **encrypted, portable bundle** — e.g. to move your identity to a new machine. | **stopped** |
| `freenet secrets import` | Import a bundle produced by `export` on another node. | **stopped** |

**Secret backups are pruned automatically and capped at 64 MiB (since v0.2.172).** Every time a secret changes, your node keeps a backup (snapshot) of the earlier value. These are the copies that `freenet secrets snapshots` lists and `freenet secrets restore` uses. Before v0.2.172, a secret's old backups were trimmed only when that secret was written again. A delegate that stopped being used, or was replaced by a newer version, kept all its backups on disk forever, and there was no overall limit. Since v0.2.172 the node runs a cleanup 60 seconds after it starts and then once every 24 hours. The cleanup applies the normal per-secret retention rules to every delegate, including idle ones. It then keeps the total size of all backups under 64 MiB. When over the limit it deletes the oldest backups first, starting with delegates that are no longer registered. It always keeps at least the newest backup of every secret that still exists. It never touches your current secrets, the `.keys` files or `quarantine-*` folders. It also removes leftover per-user backup folders from older versions on nodes that host other users. To change the limit, set the environment variable `FREENET_SECRET_SNAPSHOT_TOTAL_BYTES` to a number of bytes. Set it to `0` to remove the overall limit (per-secret trimming still happens). If the value is not a number, the node logs a warning and uses 64 MiB. Setting `FREENET_DISABLE_SECRET_SNAPSHOTS` turns the cleanup off along with snapshots. The cleanup is also skipped while the node's key-mismatch protection is active. When the cleanup actually deletes backups to stay under the limit, the node logs at INFO "secret snapshot sweep: enforced global snapshot byte cap", with counts of the files and bytes removed. Because old backups can now disappear on a schedule, stop the node before running `freenet secrets restore`. On a running node, the next cleanup can trim the history you just restored.

**Each delegate's secrets are capped at 64 MiB (since v0.2.177).** Before v0.2.177 a delegate could keep writing secrets until your disk was full. Now each of your own node's delegates gets 64 MiB of secret storage, covering stored values, the key list and backup history. Each file counts in 4 KiB steps, so many tiny secrets use more than their raw size. A write past the limit is refused with "delegate secret quota exceeded: used ... bytes, limit ... bytes, attempted ... more bytes". Nothing is deleted; a delegate already over the limit keeps its data but cannot grow. Change the limit with `local-delegate-secret-quota` (bytes) in `config.toml`, `--local-delegate-secret-quota` or `LOCAL_DELEGATE_SECRET_QUOTA`; `0` turns it off. It is separate from the per-user quota for hosted visitors. Also since v0.2.177, a secret's key can be at most 1 KiB and a new secret value at most 16 MiB, and a delegate that creates another delegate can pass at most 64 KiB of parameters. Oversized requests are refused with a rate-limited WARN. Normal apps such as River stay far below these limits.


**Delegates that hold your secrets are harder to wedge (v0.2.135).** Delegate
WebAssembly now runs under the same **wall-clock time limit and panic capture**
that contracts already had, so a delegate that hangs or panics is stopped and
reported instead of tying up the node — and delegate execution was moved off the
node's serial loop, so a slow delegate no longer blocks unrelated work. A
related fix means each secret is **decrypted once per read** rather than
repeatedly, which shortens the window in which plaintext exists in memory.
Nothing changes in how you use `freenet secrets`; the guarantees underneath it
got stronger.

**Backends:** `keyring` (OS keychain / Credential Manager — strongest for
desktops; the auto-resolver deliberately does *not* pick it silently, because it
can trigger an OS consent prompt: opt in with `provision`), `systemd`
(systemd-credentials — good for Linux servers), `file` (portable default).

**Moving to a new machine:** stop the node → `secrets export` → copy the bundle
→ install Freenet on the new machine → `secrets import` → start. The bundle is
always encrypted (passphrase-derived key), so it is safe to carry on a USB
stick — but treat it like the keys it contains.

**Moved River rooms show up when River was already used on this peer (since v0.2.181).** Before v0.2.181, River's room list followed the "keep what is already here" rule. So if you had opened River on your peer before moving your data there, the import said it worked but the moved rooms never appeared: they were stored, just not listed. Since v0.2.181 the node combines the two room lists, with or without `--overwrite`. Every other item that already exists keeps your peer's version, unless you use `--overwrite`. When the import finishes, the page tells you which items were already on this peer and kept. It asks you to reload River (or any app) if it is open, and to keep your access key until you have checked everything arrived. If you imported before v0.2.181 and rooms are missing, run the import again on v0.2.181 or later.

**Importing into a node that already has data (since v0.2.181 for Delta).** An import never replaces data already on your node, with the dashboard's **Import your data** card or with `freenet secrets import` without `--overwrite`. A secret that already exists is kept and reported as skipped. Some apps keep a list of what they hold: River a list of your rooms, Delta a list of your sites. Those lists are always combined, even with `--overwrite`. Before v0.2.181 this was done only for River, so sites moved into a node that had already used Delta were stored but did not appear. Now they appear next to your existing sites. If you imported with an older version and sites are missing, upgrade and import the same bundle again. There is nothing to configure.

**Make backups a habit, not just a migration step.** Your delegate keys are the
one thing on your node that cannot be re-fetched from the network — if the disk
dies and there is no bundle, identities and room keys are gone permanently.
Run `secrets export` after creating any identity you care about and after any
significant new secret, and store the bundle (plus its passphrase, separately)
somewhere that doesn't share fate with the machine. Everything else — hosted
contract state, caches, the binary — is replaceable; the secrets are not.

**A disk error is no longer mistaken for "no secret" (since v0.2.164).** Before this version, if your node could not read a delegate's secret, or its list of stored keys, from disk (an I/O error, a permissions problem, or too many open files), the delegate was told the secret did not exist or that it had no secrets. An app could then act as if you had no keys: it might show an empty identity, or create a new key and save it over the one it could not read. Since v0.2.164 the node stops that request instead. The app gets an error saying "delegate secret storage read failed (not a missing secret) ... retry it", and the delegate cannot write or delete secrets for the rest of that request. Your log shows an ERROR line such as `secret read I/O failure (not an absent secret); poisoning this delegate call` or `secret enumeration I/O failure (not an empty set); poisoning this delegate call`. If you see it, check the disk, the permissions on the `secrets/` directory and the open-file limit, then retry in the app. Your stored secrets are not changed. A secret that really is missing is still reported as not found.

**A secret that is on disk but can't be decrypted is now logged (since v0.2.167).** If a stored secret exists but fails to decrypt or authenticate, the delegate is still told the secret does not exist. This usually means the key-encryption key (KEK) now in use is not the one the secret was encrypted with, or that the file is corrupt. Before v0.2.167 nothing appeared in your log when this happened. Now your log shows a WARN line: `secret read failure: blob present but failed to authenticate; the delegate sees it as absent (possible key-encryption-key mismatch or corruption)`. A disk I/O error on a present secret still stops the delegate request with the ERROR described above, and now also logs `secret read failure: blob present but read failed with an I/O error`. These lines name the delegate and the on-disk name of the affected file, which is a hash for a secret. They never show the secret's name or contents. Each delegate/file pair is logged at most once every 10 minutes, and `suppressed_since_last_log` tells you how many failures were not logged in between. If you see the authentication message, run `freenet secrets kek-status` and check that the KEK fingerprint is the one you expect, especially after changing machines, restoring a backup or switching KEK backend. Fix the KEK before letting an app create new keys, because the old ones are still on disk. The node also adds counts of these failures to its telemetry, as totals only. A secret that really is missing is not logged.

**Your node now notices if it has the wrong master key (since v0.2.172).** Your node's delegate secrets are encrypted under its master key (KEK). If the node starts with a different KEK than the one that wrote them, the secrets cannot be decrypted. That can happen if you copied another node's `node_kek` file, switched to a different keyring entry, or deleted the `kek_backend` file so a new key was generated. Before v0.2.172 this failed silently: every secret looked missing, and an app could create new keys and save them over your real ones. Since v0.2.172 the node keeps a small check file, `secrets/kek_check`, and tests the key at every start. If the key is wrong, the node still runs, but it refuses every change to node-local delegate secrets (writes, removals, imports and snapshot restores), so nothing can be overwritten. At startup it logs an ERROR beginning "The node KEK does not match the one that wrote this node's delegate secrets". Each refused change logs "refused a delegate secret change: the node KEK does not match ..." (repeats are rate-limited). Secrets that belong to hosted users are not affected. There is nothing to configure.

Run `freenet secrets kek-status --secrets-dir <path>` to see the state: `matches`, `unverified` or `MISMATCH`. If you start the node with `--cipher` / `--nonce`, pass the same options to this command. To fix a mismatch:

- **Best fix: put the right key back** (the backend named in `kek_backend`: its `node_kek` file, keyring entry or systemd credential). The next start checks it and everything is readable again.
- **If the old key is gone for good:** stop the node, then, as the user that owns the secrets directory, run `freenet secrets kek-reset --secrets-dir <path> --db-dir <path>`. It works only when kek-status reports MISMATCH. You must type `reset` to confirm, or pass `--yes` in a script. It deletes nothing. Secrets that cannot be decrypted are moved into `secrets/quarantine-<time>/`, and the node then accepts the current key. Quarantine folders are never removed automatically.
- **If the old key turns up after a reset:** first put the old key back, then delete `kek_check`, then move the quarantined files back. Do it in that order: deleting `kek_check` while the wrong key is still in place lets delegates write under it.

**A secret the node can't decrypt is no longer overwritten (since v0.2.172).** If a stored secret fails to decrypt or authenticate, or its file can't be read, the delegate is still told the secret does not exist. Before v0.2.172 an app could then create a new key and save it under the same name, and the old secret was lost for good. Since v0.2.172 the node refuses to write over that file. The old file stays on disk unchanged and no snapshot is taken. The app gets an ordinary storage error, so saving that secret fails until you fix the cause. Your log shows a WARN line: `refused to overwrite an existing secret that does not authenticate; the data is left on disk and reads report it absent`. The line names the delegate, the secret's on-disk name (a hash, never the secret's name or contents) and `refused_total`. To keep the log quiet, the node logs only the 1st, 2nd, 4th, 8th (and so on) refusal. The running total is also in the node's resource metrics and telemetry as `secret_overwrites_refused_unauthenticated`. If you see this, first run `freenet secrets kek-status` and check that the KEK fingerprint is the one you expect, especially after moving machines, restoring a backup or switching KEK backend. If the wrong KEK was the cause, fixing it brings the secret back. Remove the secret only if you are sure the KEK is right and the file is really damaged. The app can then save a new value. There is nothing to configure.

Full operator documentation: `docs/secrets-at-rest.md` in the source repository.

## 17. Storage and Resource Tuning

Your node hosts a share of the network's contract state. Three dials bound it:

| Dial | Default | Notes |
|---|---|---|
| `--max-hosting-storage` | follows the disk budget (since v0.2.173) | Optional cap on contract state **kept on disk**. Unset, state may use the disk budget minus WASM code and the compile cache (16 MiB floor). Set it only to hold state lower. Before v0.2.173 the default was memory ÷ 8, clamped 128 MiB–1 GiB. |
| `--hosting-disk-pct` | 0.5 | Fraction of the disk capacity available to Freenet used to size the aggregate disk budget. The effective budget is the **minimum** of the two budgets. |
| `--max-hosting-disk` | 5 GiB on a desktop peer, 32 GiB on a gateway or `--hosted-mode` server (since v0.2.175; 32 GiB everywhere before) | Hard cap on the disk budget regardless of disk size. Since v0.2.173, raising it raises state storage too. |

**Your node may use more disk after updating to v0.2.173.** Contract state is no longer capped at 1 GiB by default. It can grow up to the disk budget: by default half of the disk space available to Freenet, at most 32 GiB (5 GiB on a desktop peer since v0.2.175, below). On upgrade, a saved `max-hosting-storage` equal to the old 1 GiB default, the 32 GiB default of that release, or your `--max-hosting-disk` is dropped automatically. Any other value you set is kept. To keep the old footprint, set `--max-hosting-storage 1073741824`, or lower `--max-hosting-disk` or `--hosting-disk-pct`. Eviction now follows one combined decision across disk, RAM, CPU, bandwidth and message rate (§11.6).

**Desktop peers use at most 5 GiB for hosting by default (since v0.2.175).** Before v0.2.175, every node's disk budget was half of the disk space available to Freenet, capped at 32 GiB. Since v0.2.175, an ordinary desktop peer is capped at 5 GiB. Gateways and nodes started with `--hosted-mode` keep 32 GiB. If your `config.toml` was written by an older release and holds `max-hosting-disk` equal to the old 32 GiB default, a desktop peer ignores it and uses 5 GiB. To keep more, set `--max-hosting-disk` (env `MAX_HOSTING_DISK`) yourself, for example `--max-hosting-disk 34359738368` for 32 GiB. If you set `--max-hosting-storage` above 5 GiB and left `--max-hosting-disk` unset, the disk cap stays at 32 GiB. When the cap drops below what your node holds, it sheds the excess gradually over tens of minutes, not at once (§11.6).

Other useful dials:

- `--module-cache-budget-bytes` — cache of compiled contract WASM. Default
  64 MiB on an ordinary peer since v0.2.172; on gateways and hosted nodes it
  scales with RAM (RAM/8, clamped 64 MiB–4 GiB). Raise it on a busy node with
  many contracts to avoid recompilation churn.
- `--max-blocking-threads` — WASM execution parallelism (default 2×CPU cores,
  clamped 4–32).

**Ordinary peers use a small memory footprint (since v0.2.172).** A node started without `--is-gateway` and without `--hosted-mode` (a normal desktop or laptop peer) now sizes itself as if it had at most 512 MiB of RAM, however much the machine has. It also uses at most 2 contract executors and at most 4 async worker threads. In practice:

- Hosting is not covered by the 512 MiB limit (since v0.2.173). On v0.2.172 an ordinary peer had only 64 MiB of RAM for hosted contracts, evicted most of them, and served less to the network. Now every node gets one eighth of the machine's real RAM, or of its cgroup / systemd `MemoryMax` if smaller, for hosted contracts. The minimum is 64 MiB; if the node cannot read its limit, it assumes 1 GiB. A 16 GiB laptop gets about 2 GiB. If your peer hosted very little on v0.2.172, update.
- The default `--module-cache-budget-bytes` is 64 MiB.
- The node's other internal caches (module, delegate, contract-interest and outbound-transfer) are still sized from 512 MiB.
- QUIC sizes its buffers as if the machine had at most 2 GiB, which allows about 80 connections. That is still above the peer default of 64.

On a machine with less RAM, or a smaller cgroup / systemd `MemoryMax`, the smaller figure still applies. Gateways and nodes run with `--hosted-mode` keep scaling with the machine's full RAM and CPU count, as before. There is no switch to turn this off. If a busy peer needs more, set `--module-cache-budget-bytes` yourself, or set `FREENET_RUNTIME_POOL_SIZE` for more executors. Values you pass explicitly are honoured.

At startup the INFO line "Tokio runtime configured with bounded thread pools" shows `desktop_profile=true` on such a peer.

Upgrade note: on a peer whose `config.toml` holds `module-cache-budget-bytes` equal to the old automatic value for that machine (RAM/8, clamped 64 MiB–4 GiB), the value is ignored and the new 64 MiB default is used. This also happens if you typed that exact number yourself. To keep it, pass it with `--module-cache-budget-bytes` or the environment, or write a different value. When you turn a peer into a gateway or hosted node, a saved 64 MiB is likewise re-derived to the full-RAM default.

**Fewer threads on a desktop node (since v0.2.172).** A node that is not a gateway and not running in hosted mode now runs at most 4 async worker threads (fewer if the machine has fewer cores), however many CPU cores the machine has. Before v0.2.172 it started one per core, so a 16- or 32-core laptop had 16 or 32 mostly idle `freenet-main` threads. Gateways and hosted nodes still start one per core. To decide this, the node also checks `is-gateway`, `hosted-mode` and `max-blocking-threads` in config.toml when the command line does not set them. It reads the file in `--config-dir`, or in the default config directory if no `--id` is given. A value on the command line takes precedence. Threads that do blocking work (WASM execution, storage, compression) now stay alive for 60 seconds when idle, instead of exiting after Tokio's default of 10 seconds and being started again. The default for `--max-blocking-threads` is unchanged: 2× CPU cores, clamped 4–32 (8 if the core count cannot be read). The startup log shows the result, for example "Tokio runtime configured with bounded thread pools worker_threads=4 max_blocking_threads=32 thread_keep_alive_secs=60 desktop_profile=true" on a machine with 16 or more cores. The 4-worker cap has no setting to change it.
- `--compile-isolation off|dry-run|enforce` (env `FREENET_COMPILE_ISOLATION`, config `compile-isolation`; since v0.2.168; Linux only, other platforms ignore it). **Since v0.2.175 the default is `enforce`;** before, it was `off`. Your node checks new contract code in a separate helper process with hard CPU and memory limits, and refuses code that fails the check. With `dry-run`, the check runs beside the normal compile and only logs what it would refuse. Delegate code is checked under `enforce` only on a node started with `--hosted-mode`.

  Upgrading: releases before v0.2.175 wrote `compile-isolation = "off"` into `config.toml` even if you never set it. If your `config.toml` has no `config-format` line, an `off` in it is treated as that old default and ignored. Your node then runs `enforce`, rewrites the file without the key, and logs at INFO "config.toml holds compile-isolation = "off" written automatically by a release before config format 2 ... so it is read as unset". To really keep isolation off, pass `--compile-isolation off`, set `FREENET_COMPILE_ISOLATION=off`, or put `config-format = 3` and `compile-isolation = "off"` in the file. A mode you set by flag or environment variable is saved and kept on later upgrades.

  The helper needs memory: a service `MemoryMax` large enough for your node plus one helper, or no limit. Since v0.2.177 the helper's share grows with the number of threads your node uses to compile contract code: the minimum is about 2.35 to 2.78 GiB, depending on CPU quota, and about 2.49 GiB on the standard unit (`CPUQuota=200%`). Before it was about 2.34 GiB. If you set a limit yourself between about 2.34 GiB and your node's new minimum, raise it to at least 2.8 GiB, or the node compiles code without the limits after you upgrade. Since v0.2.174 `freenet service install` sets 4 GiB on machines with about 5.33 GiB of RAM or more. If the helper cannot run under the default, your node keeps working and compiles code without the limits. It logs one WARN, "compile isolation (on by default) cannot run on this node ...", and the home page shows no banner. If you set the mode yourself and it cannot run, the log shows repeated errors and the Apps tab shows "Compile isolation is requested but not running on this node (see the log); contract code is compiled without its CPU and memory limits". The "Compile isolation is running, but this node is short of memory under its service limit ..." banner means new contract code is refused for now and can be retried later.

Since v0.2.126–0.2.127 the node bounds overall peer memory (~2 GiB cap) and
bounds the compiled-WASM cache by actual disk headroom as well as RAM.

**Contract code is compiled with optimization (since v0.2.175).** Your node now compiles contract and delegate code with the optimizer on; before, it was off. In measurements on x86-64, one River delegate update took about 450 ms instead of 540-595 ms, and compute-heavy loops (hashing, signatures, CBOR) were about 8% faster at the median and up to 28% faster. Each call also has fixed costs the optimizer does not change, so the saving per call is smaller. Other platforms were not measured. Compiled code is 9-18% smaller, so the module cache and compile cache hold more contracts in the same space. Each compile takes about 3-16% more CPU. The recursion depth at which a contract hits its 512 KiB stack limit also changes slightly. The first time your node runs v0.2.175 or later, it recompiles each cached contract once, as it is next used, so expect somewhat higher CPU for a while after the upgrade. There is nothing to configure.

**Internal memory bounds (since v0.2.176).** The node's records of which local app waits for which answer are now bounded: idle ones are removed after two minutes, and at most 4,096 requests, 4,096 contracts and 256 apps per contract are tracked; the oldest is dropped past that and the app can retry. Rare INFO lines such as "tx_to_client hit capacity; evicted LRU transaction" are harmless under heavy load; report them if frequent on a quiet node. Retry bookkeeping for update broadcasts that found no peers is now cleared after 60 seconds. There is nothing to configure.

**Linux memory allocator changes (since v0.2.172).** The Linux binaries Freenet publishes (x86_64 and arm64, built for musl) now use the mimalloc memory allocator instead of musl's built-in one. At startup the node also tells the kernel not to use transparent huge pages for its own process. This is meant to avoid lock contention, and the CPU spikes it can cause, when a busy node gives freed memory back to the operating system. You may see steadier memory use (RSS) in `top` or `systemctl status`. A node you build yourself for glibc (linux-gnu) still uses jemalloc, now with a built-in configuration: at most 4 memory arenas, freed pages given back after about 2 seconds, and one background thread that does this. On a glibc build you can still override these settings with the `MALLOC_CONF` environment variable, for example `MALLOC_CONF=dirty_decay_ms:10000`. The published musl binaries do not read `MALLOC_CONF`. macOS and Windows are unchanged, and there is nothing to configure.

> **Correction.** Earlier editions of this section said that since v0.2.126 the
> node sized hosting eviction from *"live memory measurements rather than a
> hardcoded per-contract overhead estimate."* That overstated it. Until
> **v0.2.141**, the RAM each hosted contract cost was charged at a **fixed
> estimate of 1 MiB per contract**. Only from v0.2.141 does the node count what
> hosted contracts actually hold in memory.

**Hosting RAM is measured and sized automatically.** Hosting costs memory as
well as disk — mostly the summaries neighbouring peers send so your node can
keep each hosted contract current. Since v0.2.141 the node counts those bytes
instead of assuming 1 MiB per contract. The budget is one eighth of the node's
memory limit (physical RAM, or a smaller cgroup / systemd `MemoryMax`), never
below 64 MiB. From v0.2.141 to v0.2.172 the `--hosting-mem-share` option set
that share; since v0.2.173 it is ignored and logs a WARN (§6.2).

**Two corrections landed in v0.2.136, and earlier revisions of this manual had
both of them wrong.**

*First, the default was not a flat 1 GiB.* From v0.2.136 to v0.2.172 it was
one eighth of the memory available to the node, clamped to between 128 MiB and
1 GiB. Since v0.2.173 it follows the disk budget instead (above).

*Second, this dial governs **disk**, not RAM.* Contract state is kept on disk;
only bounded caches of it are held in memory. Calling it a "RAM-style budget",
as this manual did through revision 1.3, misdescribed what you are actually
contributing.

**How you contribute disk to the network.** Since v0.2.173 you do not need
to set `--max-hosting-storage`. State may use the disk budget minus what WASM
code and the compile cache (up to about 512 MiB) take, so the headroom is
built in. To give more, raise `--hosting-disk-pct` or `--max-hosting-disk`. To
give less, lower them or set `--max-hosting-storage`.

Worked example: with 40 GiB available to Freenet and default settings, a
desktop peer's disk budget is min(0.5 × 40 GiB, 5 GiB) = 5 GiB (since v0.2.175).
A gateway's is min(20 GiB, 32 GiB) = 20 GiB, and contract state may use about
19.5 GiB of it. On a larger disk the cap binds unless you raise
`--max-hosting-disk`. More disk does not make your node hold more contracts
than its memory can: that ceiling is the hosting RAM share, above.

**Since v0.2.161, `--max-hosting-storage` holds as a disk bound.** In earlier releases, three things could push the disk your node used for contract state past the budget:

- A contract that grew through UPDATEs was still counted at the size it had when first stored, so its growth never triggered eviction. The node now charges each contract its current stored size after every write.
- Under heavy relay traffic from other peers, the work that frees disk after an eviction could be postponed indefinitely. It now runs at the same priority as relayed traffic, so the writes that fill the disk cannot outrun it.
- Peers could keep writing UPDATEs into the copy of a contract your node had already evicted. Those bytes stayed on disk without counting against any budget. Now an UPDATE for a contract your node no longer hosts is passed on toward the nodes that do host it, not stored, and a broadcast for such a contract is dropped. Your node also no longer serves an evicted copy as a fallback answer to a GET.

If your node was over its budget before you upgraded, expect it to evict contracts and free disk soon after it starts on v0.2.161. This needs no action, and there are no new flags or changed defaults.

The defaults are deliberately conservative: a stock node donates a bounded,
predictable amount of your disk and memory. Raising the budgets makes your node
a more valuable network citizen; it never grows unbounded either way.

## 18. First Steps as a Developer

Everything on Freenet — every app, every chat room — is contracts plus
delegates plus a web front-end, and the tooling is a single CLI:

```bash
cargo install --path crates/fdev     # or: cargo install fdev
```

| `fdev` command | Purpose |
|---|---|
| `fdev new` | Scaffold a new contract or web-app package. |
| `fdev build` | Build a contract/delegate/web-app to WASM. |
| `fdev publish` | Publish a contract or app to the network (or your local node). |
| `fdev query` | Show your node's open peer connections. |
| `fdev diagnostics` | Detailed node state: network, subscriptions, metrics. |
| `fdev inspect` | Compute a contract's ID without publishing. |
| `fdev verify-merge` | Check that a contract's merge obeys the laws the network requires (order-independence, associativity, idempotence) — the *same* verifier the network runs. A contract that fails here cannot converge on the network. Formerly named `conformance`. *(New in v0.2.129–0.2.133.)* |
| `fdev website init/publish/update` | Keypair-based publishing of static websites on Freenet. |
| `fdev commands get/subscribe/update` | Raw contract operations against a node's WebSocket API. |

**Associativity and capped contracts (since v0.2.147):** a contract that keeps only a limited history, such as a chat room with a message cap, a feed or a log, can give slightly different results depending on how three updates are grouped when they are merged: merging A with B first and then the result with C, or merging B with C first and then A with that result. For example, one grouping drops an old message to make room, while the other keeps it. Since v0.2.147, `fdev verify-merge` and the dashboard's "Merge laws" card no longer report this as a violation, as long as the two results reach the same state after further merges (up to 4 passes). An associativity violation is reported only when the two results do not settle on one state, or when the contract rejects one of them as invalid. If the 4 passes run out before a verdict, the case is reported as inconclusive and does not count against the contract. If an earlier version flagged a capped contract (for example a River room) as "Violation — removal-eligible" for associativity, upgrade and check again. The flag was most likely a false positive.

**Large state corpora (since v0.2.153):** when you give `fdev verify-merge` more states than it can pair, it samples them, 24 by default. The last state you supplied and the largest state are always sampled, and the cases from your newest states are queued first, so if the `--max-cases` budget runs out it is cases from earlier states that are dropped (before v0.2.153 the budget dropped the newest states first). Alongside the existing counts of cases skipped for size and for the budget, the report now also says how many cases sampling left out. None of these skipped cases change the verdict unless every case was skipped. To sample more, pass `--max-states-paired N` (3 to 1000); generation time grows with the square of N, and more pairs compete for the same `--max-cases` budget. Raising `--max-case-bytes` lets triples of big states fill the associativity checks, so some triples of small states that ran before may no longer run.

**Contract parameters at most 256 KiB (since v0.2.177):** a node refuses a contract whose parameters are larger when it first sees it. Put large data in the contract state instead.


**Breaking for delegate authors in v0.2.136:** the *synchronous* delegate
contract-write host functions have been removed. A delegate that wrote contract
state through them must move to the asynchronous path (the same one that carries
the network GET/SUBSCRIBE described below). Rebuild and test any delegate that
writes contract state before publishing against this release.

**For delegate authors in v0.2.137:** a request for a delegate a node does not
have now fails with the typed `DelegateError::Missing(key)` in network mode — the
same error `freenet local` already returned. Previously a networked client only
got a generic `OperationError` carrying a string, so it could not tell "this node
doesn't have that delegate" apart from "this node failed", which is exactly the
distinction a migration probe across predecessor delegate versions depends on.
Match on the typed variant rather than parsing error text. Those misses are also
no longer logged at error level, so probe traffic no longer fills the error log
you use for triage.

**Delegate subscriptions are durable as of v0.2.137**, within limits your app
should not assume away: 4096 persisted, 512 re-established over the network per
boot, and nothing migrated when you publish a new version of a delegate (a new
delegate key is a new identity — re-subscribe on first run). §4 has the
user-facing view of the same change.

**New for delegate authors in v0.2.138: manifests and capabilities.** A delegate
that must run with no app tab open declares it in a manifest compiled into the
WASM:

```rust
#[delegate(manifest(lifecycle = [..], capabilities = [Background]))]
```

The node reads the manifest at registration, asks the user once *in its own
prompt* — you cannot author or style it — and stores the answer against the
**app**, not against your delegate, so shipping a new delegate build does not
re-prompt your users. Your delegate then receives `LifecycleEvent::Installed`
once per node and `LifecycleEvent::NodeStarted` after each start, but only if
your manifest lists that kind *and* the app holds the grant. Design for the grant
being absent: that is the default, and a refusal lasts a week.

Three limits to build against: one delegate may be bound to at most **8 apps**
(background delivery is enabled if any bound app holds the grant); unprompted
runs are budgeted for both time and contract operations, per delegate and
node-wide, and are refused with a retry-later once spent; and a delegate whose
registered parameters exceed **64 KiB** receives no lifecycle events at all.

**Periodic wake-ups, v0.2.139.** Add schedules to the same manifest and receive
`InboundDelegateMsg::WakeupFired { tag }`:

```rust
#[delegate(manifest(capabilities = [Background], wakeups = [sync = 3600]))]
```

They are declared in the manifest rather than requested at run time on purpose,
and the reason is a compatibility one worth copying: a node that predates the
feature skips an unknown JSON field and honours the rest of your manifest,
whereas a new host import would have failed instantiation and a new outbound
message variant would have failed decoding of the entire outbound batch. One
delegate build therefore works on old and new nodes alike.

Build against the bounds: the interval is clamped to **60 s – 7 days**, tags are
**1–64 bytes**, and a delegate gets at most **4** schedules. Only one fire per
`(delegate, tag)` may be pending. Each fire re-checks that your manifest still
lists the tag *and* that a bound app still holds the Background grant, so treat
revocation as something that can happen between any two fires. Fires are metered
by the same duty budget as lifecycle runs, and a fire that cannot run — parked
delegate, spent budget — is deferred and then given up rather than queued.
Nothing about a pending fire is persisted; schedules are re-armed at node start,
after a registration, and after a grant. Requires `freenet-stdlib` 0.12.1.

**New for delegate authors in v0.2.135.** V1 delegates can now issue **GET and
SUBSCRIBE against the network**, not just against state the node already holds,
and V2 delegate contract writes propagate to the network. Two constraints to
design against: a delegate may hold at most **256 contract subscriptions**, and
exceeding that **evicts the least-recently-notified** subscription rather than
returning an error — so a delegate that quietly depends on a dormant
subscription can lose it. The cap is intentionally not configurable, so you can
rely on it being the same number on every peer. Delegate WASM now also runs
under a wall-clock backstop with panic capture, so an infinite loop in your
delegate surfaces as a reported failure instead of a hung node. This release
also moves to **`freenet-stdlib` 0.10.0** — rebuild against it before publishing.

The recommended path: run a node in **local mode** (`freenet local` — a
sandboxed node with no network traffic), then build and publish against it, then
graduate to the real network. Study the example app `apps/freenet-ping` in the
source tree — a minimal but complete contract + client that exercises the full
put/subscribe/update cycle. The developer-facing architecture documentation
lives in `docs/architecture/` and the whitepaper.

<div class="page-break"></div>

## 19. Monitoring: Exporting Your Node's Metrics

*New in v0.2.134.* Your node can export its own metrics — transport, ring,
contract queue, memory — to any OpenTelemetry (OTLP/HTTP) collector you run:
Prometheus with the OTLP receiver, Grafana Alloy, the OpenTelemetry Collector,
or a hosted service. This is how you graph your own node over time instead of
reading a number off the dashboard.

It is **off by default**, and it is a different thing from `telemetry-enabled`
(§6.2), which sends a small amount of data to the project's own dashboard.
Turning one on or off has no effect on the other; they share no setting.

### 19.1 Turning it on

In `config.toml`:

```toml
otel-telemetry-enabled = true
otel-endpoint = "http://collector.example:4318"
```

or on the command line:

```bash
freenet network --otel-telemetry-enabled \
    --otel-endpoint http://collector.example:4318
```

`--otel-telemetry-enabled=false` turns it back off without editing the file, and
`FREENET_OTEL_TELEMETRY_ENABLED` works as an environment variable (unlike a
plain flag, it honors `=false`). Nodes started with `--id` — test networks and
the integration harness — never export, whatever the configuration says.

| `config.toml` key | Default | Meaning |
|---|---|---|
| `otel-telemetry-enabled` | `false` | Enable the exporter |
| `otel-endpoint` | none | Collector base URL; `/v1/metrics` is appended for you |
| `otel-auth-mode` | `disabled` | `disabled` sends no `Authorization` header; `freenet` sends a signed token (§19.3) |

### 19.2 Endpoint gotchas worth knowing before you debug

The standard OpenTelemetry environment variables take priority over
`otel-endpoint`, and three of them bite:

- **The two endpoint variables are not interchangeable.**
  `OTEL_EXPORTER_OTLP_METRICS_ENDPOINT` is used exactly as written and must
  include the full path (`http://collector:4318/v1/metrics`), while
  `OTEL_EXPORTER_OTLP_ENDPOINT` takes the base URL only
  (`http://collector:4318`). Getting them backwards produces a 404 on every
  export.
- **The timeout variables are in milliseconds.**
  `OTEL_EXPORTER_OTLP_TIMEOUT=10` means 10 ms, and every export will time out.
  The node warns about implausibly small values.
- **`OTEL_EXPORTER_OTLP_COMPRESSION` is not supported.** Setting it makes the
  exporter fail to start, leaving you with no metrics at all; the startup
  warning names the cause.

Always include the scheme: a bare `collector:4318` parses as a URL but cannot be
sent. When an environment variable overrides your configured endpoint, the node
says so at startup, and the "OTel metrics exporter started" log line always
names the endpoint actually in use — check that line first when nothing arrives.
With no endpoint configured anywhere, the exporter targets
`http://localhost:4318`. The default export interval is 60 seconds
(`OTEL_METRIC_EXPORT_INTERVAL`).

### 19.3 Authentication, and why credentials refuse to travel in cleartext

For most setups leave `otel-auth-mode` at `disabled` and carry whatever your
collector wants in `OTEL_EXPORTER_OTLP_HEADERS`:

```bash
OTEL_EXPORTER_OTLP_HEADERS="Authorization=Basic $(printf 'user:pass' | base64)"
```

The node never overwrites an `Authorization` header you set this way, so
ordinary header auth works in the default mode with nothing Freenet-specific.

Whichever kind of credential is in play, the node refuses to leak it:

- **A credential requires `https://`** unless the collector is on loopback.
  Plaintext `http://` to anything other than `localhost`/`127.0.0.0/8`/`::1`
  fails the export with a warning rather than putting the credential on the
  wire. (The loopback exemption covers the common case, a collector sidecar on
  the same host.)
- **Redirects are not followed**, so an `https` endpoint cannot bounce your
  header to an `http` one.
- **`HTTP_PROXY`/`HTTPS_PROXY` are ignored.** Otherwise a proxy set in your
  environment would receive an export aimed at `http://localhost:4318` —
  passing the loopback exemption and leaving the machine anyway. If your
  collector is only reachable through a proxy, point `otel-endpoint` at the
  proxy.
- **Credentials are redacted from logs** (see §10).

`otel-auth-mode = "freenet"` is for collectors that verify Freenet node
identities: it adds a bearer token signed with your node's transport key, so the
collector can confirm the metrics came from the node they claim to. Enable it
only for a collector that actually checks those tokens — it ships a signed
assertion of your node's identity to wherever it is pointed. The verification
rules a collector must implement are in `docs/otel-metrics.md` in the source
tree.

### 19.4 What gets exported, and how your node is identified

Instruments cover transport (bytes, packets, transfers, NAT traversal, RTT,
congestion window), operations by type and result, ring connections and lattice
neighbors, hosted contracts by reason and bytes, contract-queue depth and
rejections, gateway connect failures, and process RSS
(`freenet.process.memory.rss`, Linux only — an empty series on macOS and Windows
is expected, not a broken pipeline).

Since v0.2.176 the exporter also sends `freenet.hosting.refused_growth`. This counter shows growing updates the disk budget refused, with attribute `hosted` = `true` (the contract was hosted on your node) or `false` (§11.6).

**How long your node took to join (since v0.2.145).** Two gauges show how quickly a freshly started node found its first peer:

- `freenet.bootstrap.time_to_first_ring_connection_ms`: milliseconds from process start to the node's first ring connection. It is recorded once per run. If the node later loses all its connections and rejoins, the value stays the same, because a rejoin is a reconnect and not a slow first join. There is no datapoint until the first connection exists.
- `freenet.bootstrap.connect_attempts_before_first_connection`: the number of join (CONNECT) attempts the node made before that first connection. It is reported from startup, stops counting once the node is connected, and then keeps its final value.

These gauges tell you whether a slow start came from slow first contact (high time, many attempts) or from slowly filling out the rest of the connections. That second part is what `freenet.bootstrap.completed` tracks. Gateways never get a time-to-first-connection value, because a gateway's "first connection" is just whenever someone dials it, and their attempts gauge stays at 0. The project telemetry (`telemetry-enabled`) carries the same two numbers as `bootstrap_time_to_first_ring_connection_ms` and `bootstrap_connect_attempts_before_first_connection`. Neither contains peer addresses.

Since v0.2.174 contracts share the node's contract-processing loop fairly: within each priority level the contract that has used the least loop time goes next, so one costly contract slows mainly itself. Two metrics show this: `freenet.contract.queue.vt_spread` (gauge, microseconds, attribute `queue` = `client_local`, `network_relay` or `background`), the gap in charged loop time between the most- and least-charged contracts with queued work, and `freenet.contract.queue.idle_debts_dropped` (counter), how often a remembered charge was forgotten because the cap was reached; it should normally be low.

Every batch carries two resource attributes: `freenet.node.pubkey` (your node's
transport public key) and `freenet.node.fingerprint` (the short form shown in
the dashboard). **Both are sent in every auth mode, `disabled` included** —
`disabled` withholds the signature, not the identity, because metrics with no
node id to group them by would be useless. If you do not want a node
identifiable to a collector, do not export to that collector.

Export failures never affect the node: a collector that is down produces a
warning naming the endpoint and reason — once per failing streak, not once per
interval — and an informational line when exports recover.

<div class="page-break"></div>

# Part VIII — Uninstalling

Freenet removes cleanly:

```bash
$ freenet uninstall            # interactive: asks what to do with your data
$ freenet uninstall --keep-data   # remove service + binaries, keep data/config
$ freenet uninstall --purge       # remove everything, including data & logs
```

Add `--system` if you installed the system-wide service. On Linux,
`sudo freenet uninstall` detects an installed system service by itself
when no per-user service is installed, so `--system` is optional there. To remove only the
service but keep the binary (e.g. switching to hand-run mode), use
`freenet service uninstall` instead.

**A system service needs sudo and the full path.** If `install.sh` set up a system-wide service (`/etc/systemd/system/freenet.service`), run the uninstall as root with the binary's full path, for example `sudo /home/alice/.local/bin/freenet uninstall`. Plain `freenet uninstall` fails with "Permission denied". A bare `sudo freenet ...` usually fails with "command not found", because sudo's secure_path usually leaves out `~/.local/bin`. Since v0.2.179 the installer's closing message prints the exact line to use.

**Which data a system-service purge removes (Linux, since v0.2.179).** Before v0.2.179, running `sudo freenet uninstall` without `--system` and choosing to purge removed the service but deleted root's Freenet directories, not those of the service user. It still printed "All Freenet data, config, and logs removed.", while the node's data, config, cache and logs (delegate secrets included) stayed in that user's home. Now the purge always targets the service user, read from the `User=` line in the unit file, or the user who ran sudo if that lookup fails. If you uninstalled this way on an older version, delete that user's `~/.local/share/freenet`, `~/.config/freenet`, `~/.cache/freenet` and `~/.local/state/freenet` by hand. If the service ran as root (`User=root` or no `User=` line), the purge targets the user who ran sudo, so delete Freenet's directories under `/root` yourself.

**`uninstall.sh` removes only the per-user install.** If it finds a system unit, since v0.2.179 it tells you to run `sudo systemctl disable --now freenet && sudo rm /etc/systemd/system/freenet.service && sudo systemctl daemon-reload`. It no longer suggests `sudo freenet service uninstall --system`, which fails once the script has deleted the binary.

> ⚠️ `--purge` deletes your **secrets** too — any identities or room keys held
> by delegates are gone permanently unless you exported a bundle first (§16).

<div class="page-break"></div>

# Appendices

## Appendix A — CLI Quick Reference

| Command | One-liner |
|---|---|
| `freenet` / `freenet network` | Run the node (network mode). |
| `freenet network --otel-telemetry-enabled --otel-endpoint URL` | Export node metrics to your own OTLP collector (§19). |
| `freenet local` | Run a sandboxed local-only node. |
| `freenet --version` | Version + git commit + build timestamp. |
| `freenet service install [--system] [--no-linger]` | Install as a supervised service. |
| `freenet service status/start/stop/restart` | Control the service. |
| `freenet service enable/disable` | Persistently allow/forbid the node to run. |
| `freenet service logs [--err]` | Follow logs. |
| `freenet service doctor [--system]` | Repair a wedged install. |
| `freenet service report [--local PATH] [-m MSG] [-y]` | Diagnostic report. |
| `freenet update [--check] [--force] [--quiet]` | Update the binary; also resets an auto-update lockout (§14.2). |
| `freenet open -- <link>` | Open a `freenet:` link through your node (what the OS calls for you; §4.2). |
| `freenet service url-handler register/unregister` | Opt in to or out of `freenet:` link handling (§4.2). |
| `freenet secrets kek-status/kek-init/kek-migrate/kek-reset/snapshots/restore/export/import` | Key & secret management (§16). |
| `freenet uninstall [--purge | --keep-data] [--system]` | Remove Freenet. |
| `fdev …` | Developer tool (§18). |

## Appendix B — Default Ports and File Locations <span class="badge badge-upd">UPDATED</span>

**Ports**

| Port | Protocol | Scope | Purpose |
|---|---|---|---|
| 7509 | TCP (HTTP/WebSocket) | localhost only | Dashboard + client API |
| 31337 | UDP | internet | Peer-to-peer transport |

**Directories** (defaults; every one is overridable — §6.1)

| OS | Config | Data |
|---|---|---|
| Linux | `~/.config/freenet/` | `~/.local/share/freenet/` |
| macOS | `~/Library/Application Support/The-Freenet-Project-Inc.Freenet/` | same tree |
| Windows | `%LOCALAPPDATA%\The Freenet Project Inc\Freenet\config\` (the node has always read it there; since v0.2.181 the `freenet service` commands use it too) | `%LOCALAPPDATA%\The Freenet Project Inc\Freenet\data\` (both config and data are under Local AppData) |

Binary (installer default): `~/.local/bin/freenet` on Linux/macOS. The macOS
app symlinks the CLI tools into `/usr/local/bin`. Docker keeps everything on
the `/data` volume (binary at `/data/bin/freenet`).

## Appendix C — Exit Codes <span class="badge badge-upd">UPDATED</span>

| Code | Meaning | Action |
|---|---|---|
| 0 | Clean shutdown | none; since v0.2.181 the macOS service and the tray apps restart a node that exits 0 without being asked to stop (§11.1) |
| 42 | Update requested, network listener stopped, or gateway restarting to restore QUIC (since v0.2.160) | supervisor runs `freenet update` and restarts; normal during upgrades and gateway QUIC restores, otherwise §11.1 |
| 45 | Fatal start-up failure within 60 s (systemd, Docker, macOS launchd since v0.2.168) | supervisor runs `freenet update`; restarts at once if the binary changed, else with backoff (§11.1) |
| 43 | Another Freenet node holds the dashboard port (start-up check) | wrapper auto-resolves orphans; else §11.2 |
| 46 | Background update checker died (since v0.2.174; was exit 0 before) | supervisor restarts with backoff; never a rollback; if it repeats, §10 and §12 |
| 47 | A non-Freenet program holds the dashboard port (start-up check, since v0.2.179; was 43 before) | no update, kill or rollback; stop that program or use `--ws-api-port` (§11.2) |
| other | Crash (also 1 when the dashboard port is taken just after the start-up check, §11.2) | supervisor restarts with backoff; probation crashes may trigger auto-rollback (§13) |

## Appendix D — Glossary

- **AOF** — append-only file; the node's local event log format.
- **Contract** — WASM program + replicated public state; the unit of shared data on Freenet.
- **Dashboard** — the node's local status/app page at `http://127.0.0.1:7509/`.
- **DEK / KEK** — data-encryption key (per delegate) / key-encryption key (master); see §16.
- **Delegate** — WASM program managing private data, runs only on your node.
- **Gateway** — publicly reachable node that bootstraps new peers.
- **Local mode** — sandboxed single-node mode for development (`freenet local`).
- **Node / peer** — a running `freenet` instance participating in the network.
- **Probation** — the crash-watch window right after an update; see §13.
- **Supervisor** — systemd / launchd / tray wrapper that restarts and updates the node.
- **WS API** — the node's local WebSocket client API (port 7509).

## Appendix E — Manual Revision History & Growth Chart

The manual grows with the software and with its readers. Each row records a
revision; the chart shows how coverage has expanded. New and updated sections in
the *current* revision are additionally badged inline throughout the text.

| Manual rev | Date | Freenet version | What changed |
|---|---|---|---|
| **1.41** | 2026-12-24 | 0.2.181 | Dashboard labels corrected and apps named; Windows `service disable` and telemetry choice work; `service disable --system` sticks; port-conflict loops check for updates; delegate-created contracts published; moved River rooms and Delta sites show up; no macOS password prompt on update |
| **1.40** | 2026-12-22 | 0.2.180 | runit service support for non-systemd Linux; browser-extension grants with consent; orphan reaper replaces `pkill -f`; exit 47 gets one update check under runit and the install.sh loop; Windows PATH no longer wiped |
| **1.39** | 2026-12-21 | 0.2.179 | New exit code 47 for a non-Freenet program on the port; sudo uninstall purges the service user's data; more user-name redaction in reports; base58 gateway keys; install.sh explains a missing systemd; compiler memory freed after each compile; small updates pass a large one |
| **1.38** | 2026-12-16 | 0.2.178 | Telemetry becomes opt-in over HTTPS (off after upgrade for most nodes); per-app location consent; install.sh verifies signatures with ssh-keygen; apps can unsubscribe; version-mismatch advice no longer says `cargo install` |
| **1.37** | 2026-12-13 | 0.2.177 | Report uploads need confirmation and redact the config; `--telemetry-enabled=false` works and config `true` is honoured; `freenet local` keeps its own config; not-found backoff for GET/SUBSCRIBE; delegate output scoped per app; limits on contract logs, delegate secrets and parameters; clearer installer output |
| **1.36** | 2026-12-10 | 0.2.175–0.2.176 | Dashboard opens on Apps (status under Diagnostics); desktop peers cap hosted disk at 5 GiB; compile isolation on by default; `config.toml` keeps only chosen settings; Linux service auto-starts; auto-update opt-out honoured after exit; broadcast budget 2% of upload cap; many memory and DoS bounds |
| **1.35** | 2026-12-08 | 0.2.174 | systemd MemoryMax sized per machine (2–4 GiB); new exit code 46 for a dead update checker; large site updates no longer vanish; dead peer entries freed; packet loss priced into routing; compile cache pruned before contracts; empty `gateways.toml` warned; unwritable lockout files replaced |
| **1.34** | 2026-12-07 | 0.2.173 | One hosting decision across five limits replaces the old eviction rules; `--max-hosting-storage` now follows the disk budget (up to 32 GiB, so disk use can grow after upgrading); `--hosting-mem-share` ignored; desktop hosting RAM sized from host RAM; large apps load on first open; failed chunked uploads retried |
| **1.33** | 2026-12-06 | 0.2.172 | Regular peers now cap uploads at 1 MB/s by default (set 0 or choose Unlimited to remove it); updates trust the OS certificate store; post-quantum release signatures and QUIC key exchange; minimum compatible version raised to v0.2.157; web apps on custom domains and a busy page for full hosted nodes; KEK-mismatch detection and new `freenet secrets` commands; web archives up to 16,384 entries; idle contracts kept 7 days; desktop memory profile. |
| **1.32** | 2026-12-02 | 0.2.171 | Release signatures are mandatory in the updater, the installers and the Docker build (installers without OpenSSL 3 still skip the cryptographic check); native QUIC joins follow the gateway restart ramp and the 10-minute pause applies only after a UDP fallback; quic-max-paths now limits native connections; per-contract broadcast byte budget. |
| **1.31** | 2026-12-01 | 0.2.170 | Running a newer freenet.exe upgrades the installed Windows copy; atomic Unix binary swap and locked-backup fallback on Windows; contract code is not re-sent to peers that have it; Plumtree trims duplicate UPDATE fan-out; dashboard framing blocked and slow apps disconnected; damaged event logs and aborted requests handled; hosted per-user tracking capped. |
| **1.30** | 2026-11-30 | 0.2.169 | Upload limit settable live from the dashboard, with daily and monthly totals; non-gateway peers default to 64 connections (a persisted 200 is lowered); zstd compression between v0.2.169+ peers; idle contracts evicted sooner while the closest co-hosts keep them; bogus observed addresses ignored; related-contract PUTs resolve state locally. |
| **1.29** | 2026-11-29 | 0.2.168 | The 6 h stop on direct QUIC connects is removed; opt-in compile isolation for contract code; PUT retries a dead first hop and relays report success when they stored the contract; failed PUTs no longer leak disk charges; the macOS service wrapper backs off crash and exit-42 loops; Linux system installs get correct ownership; the updater binds version and tag; app archive permissions normalized; gzip telemetry. |
| **1.28** | 2026-11-27 | 0.2.167 | All QUIC-capable peer pairs and gateway joins now start on QUIC, and prefer gateways accept direct QUIC joins from unknown nodes; GETs served at HTL 0; helper OOM kills no longer restart the node; a public address is kept behind a LAN gateway; slow host calls no longer count against the WASM budget; failed secret reads and repeated GET NotFound are logged. |
| **1.27** | 2026-11-25 | 0.2.165–0.2.166 | A node that cannot join checks for an update without waiting for its next scheduled check; the dashboard no longer says "update required" when an older peer refuses you, and ignores malformed gateway versions; Docker `latest` never moves backwards; unrequested GET replies are no longer hosted; direct-QUIC sends retry instead of dropping. |
| **1.26** | 2026-11-24 | 0.2.164 | About a quarter of v0.2.164 peer pairs now connect directly over QUIC; a QUIC library panic no longer kills the node; background delegate runs may message other delegates; failed secret reads no longer look like missing secrets; GET responses use bounded memory; your own changes are checked and repaired at co-hosts; two join fixes. |
| **1.25** | 2026-11-23 | 0.2.163 | Hosted nodes: per-user burst raised from 100 to 500 operations and refusals now name the refused request; five legacy UDP tuning settings now log a startup warning that a future release will ignore them. |
| **1.24** | 2026-11-21 | 0.2.162 | App archive limits raised to 256 MiB unpacked and 128 MiB per file (rev 1.23's 48/32 MiB from v0.2.161 refused real sites), with clearer refusal messages and a 512 MiB unpacked-app cache; the dashboard's download totals now include QUIC traffic; joiners are held to a transient-connection budget per address. |
| **1.23** | 2026-11-20 | 0.2.161 | Relayed requests can no longer crowd out your own apps (priority queues, per-address and node-wide relay caps, overloaded relays redirect); oversized or booby-trapped app archives are refused; a second cause of large transfers failing after days of uptime is fixed; contracts and delegates can no longer reach each other's host records; `--max-hosting-storage` is now enforced for state growth and eviction. |
| **1.22** | 2026-11-18 | 0.2.160 | Unset `transport-quic` now means `prefer` on every platform; the QUIC crash breaker decides by role (peers: two QUIC-panic short runs, 24 h; gateways: 15 min doubling to 4 h, and supervised gateways restart themselves with exit 42 to get QUIC back); the startup telemetry report adds build commit and auto-update state; large transfers no longer fail after days of uptime, and large-state broadcasts use bounded memory. |
| **1.21** | 2026-11-16 | 0.2.158–0.2.159 | The QUIC data ramp started in v0.2.158 (2026-11-16 02:30 UTC; rev 1.20's "no data on QUIC" held only up to v0.2.157), so stock nodes now move their data onto QUIC over 24 hours, bringing the QUIC-memory connection limit and the crash breaker's data cost with it; v0.2.159 keeps the ramp (an emergency stop was reverted before release); quiet QUIC paths are kept up to 120 s; a per-contract merge budget replaces the merge freeze. |
| **1.20** | 2026-11-14 | 0.2.157 | Unset `transport-quic` now means `prefer` on Linux, macOS and Windows (rev 1.18–1.19 said `shadow`, and `off` on Windows), still with no data on QUIC; the one-day data ramp a later release can switch on, how to opt out, and `off` deprecated; a new §11.9 for changes that don't reach other people; crash-looping nodes can update themselves on Windows and macOS; stricter local API checks; limits on what contracts and delegates hand back. |
| **1.19** | 2026-11-09 | 0.2.156 | A bad gateway entry or a dead gateway index no longer stops startup (built-in gateways as a fallback); bandwidth limits now hold on QUIC and are shared fairly under a node-wide cap, and `total-bandwidth-limit = 0` no longer quietly throttles; nodes on `prefer` now carry data over QUIC, so a crash-breaker trip is no longer free for them; desktop programs can use an app's delegate only after you approve it. |
| **1.18** | 2026-11-04 | 0.2.155 | QUIC shadow mode is now on by default on Linux and macOS (rev 1.17's "off by default" was true only up to v0.2.154), with a new Windows short-run breaker; apps can no longer impersonate the node to a delegate; the macOS 26 menu bar icon shows again; loopback API no longer resolves the hostname at startup. |
| **1.17** | 2026-11-03 | 0.2.149–0.2.154 | Catch-up over six releases: a node that cannot download an update now stays up on a cooldown instead of restart-looping, with a daily download budget; `bandwidth-limit` actually works since v0.2.152, with its real default stated; the experimental QUIC switches and their risks; delegates on hosted nodes scoped to their user; `fdev verify-merge` checks newest states first. |
| **1.16** | 2026-10-23 | 0.2.148 | `total-bandwidth-limit` is now a real cap on everything your node uploads, with what to do when transfers stall under a low cap; a malformed packet from a peer no longer panics the connection. |
| **1.15** | 2026-10-19 | 0.2.147 | Apps left open no longer stop receiving live updates after 30 minutes; saves no longer hang for minutes when a quick check's reply is lost; `fdev verify-merge` and the dashboard stop flagging capped contracts (chat rooms, feeds) as associativity violations. |
| **1.14** | 2026-10-15 | 0.2.146 | Windows nodes no longer restart themselves on routine network errors (and exit code 42 is explained honestly); a new §11.8 for an app that keeps showing its old version, now fixed for app pages; apps opened during startup no longer go quiet for minutes. |
| **1.13** | 2026-10-14 | 0.2.145 | A one-minute live bandwidth chart on the dashboard; app links opened while the node is still joining now wait and open, instead of being dropped on the dashboard; a node silently stuck on loopback by an old `freenet local` run fixes itself; two new join-time metrics for your own collector. |
| **1.12** | 2026-10-12 | 0.2.144 | The Linux service now clears a leftover node on the same version too, instead of standing down beside it; the dashboard names the disk "Disk used" leaves out — the database file and its dead space, and the shared webapp cache. |
| **1.11** | 2026-10-10 | 0.2.143 | The node downloads an update before restarting, ending an endless restart loop on slow links; the network now refuses v0.2.120 and v0.2.121, which cannot update themselves; diagnostic reports go to `telemetry.freenet.org` and work behind TLS-inspecting proxies (updates still don't); the peer page says so when it sees no difference between peers. |
| **1.10** | 2026-10-06 | 0.2.142 | `FREENET_ROUTING_HIERARCHICAL` no longer does anything — the old router it could select is gone, and the manual's "set to 0 to fall back" was now false; the fallback-sounding variable that is *not* a replacement; peer pages redesigned around what the node learned, with the skill score moved to a new `/routing` page. |
| **1.9** | 2026-10-04 | 0.2.141 | Hosting RAM is now measured rather than charged at 1 MiB per contract, under a `--hosting-mem-share` dial this manual had never documented; a correction to §17, which had claimed live measurement since v0.2.126; the dashboard stops painting normal states red. |
| **1.8** | 2026-09-30 | 0.2.140 | `freenet:` links open apps through your own node (new §4.2), with how they are registered and what a hostile link cannot do; a NixOS module and its `services.freenet` name trap; the auto-update lockout — now documented at all, and no longer permanent. |
| **1.7** | 2026-09-28 | 0.2.139 | Periodic wake-ups: a granted app can now also run on a schedule, under the same permission re-checked at every fire and the same budget, bounded by the node at 60 s–7 days and four schedules per delegate; the permissions page gains a way back to the dashboard. |
| **1.6** | 2026-09-25 | 0.2.138 | App permissions: a delegate may ask to run with no tab open, the node (not the app) asks once, the answer belongs to the app, "Not now" holds for a week, and `/permission/apps` revokes; delegate manifests for authors; a stranded-transfer race fixed. |
| **1.5** | 2026-09-24 | 0.2.137 | Delegate subscriptions survive a node restart (with a warm-up and two ceilings); a missing app asset answers 404 instead of a 500 that leaked an OS error, and a new §11.7 for the case only the log can explain; typed `DelegateError::Missing` for network-mode clients. |
| **1.4** | 2026-09-22 | 0.2.136 | Nix as a supported deployment path; per-peer dashboard pages; fullscreen apps; probation announcements that can't cause the rollback they report; and two corrections to this manual's own storage-tuning claims. |
| **1.3** | 2026-09-11 | 0.2.135 | Update-safety warnings when crash-loop rollback is not armed; deliberate stops no longer counted as crashes; exact `config.toml` honored; SELinux/user-service install fixes; delegates reach the network under a 256-subscription cap; stdlib 0.10.0. |
| **1.2** | 2026-09-07 | 0.2.134 | Metrics export to your own OpenTelemetry collector (new §19); project telemetry endpoint moved to `telemetry.freenet.org`; corrected Matrix room; role-based gateway names; app-visible reliability fixes; credential redaction in diagnostic reports. |
| **1.1** | 2026-09-05 | 0.2.133 | First living revision: Docker install, macOS app, version-floor warning, bounded logs, memory-aware budgets, dashboard growth, `fdev verify-merge`, backup guidance. Full delta ledger below. |
| **1.0** | 2026-08-25 | 0.2.123 | Initial full manual: concepts, install, operations, ten-step self-check, troubleshooting, auto-update & rollback, secrets, tuning, developer intro, appendices. |

**Revision 1.41 delta ledger** (every badge in *this* edition traces to a row
here; "driver" names the upstream release or marks the change as editorial):

| Section | Badge | Change | Driver |
|---|---|---|---|
| §2.3 Desktop apps | UPDATED | No admin password prompt after a macOS update relaunch | v0.2.181 |
| §3 Dashboard | UPDATED | Labels corrected ("Failed connection attempts", period headings); known apps named; one cause when disconnected; "Node not responding" | v0.2.181 |
| §4 Using applications | UPDATED | Delegate-created contracts published; many-subscription apps keep updates; downloads work in Firefox and Safari; idle clients closed after 300 s | v0.2.181 |
| §4.1 App permissions | UPDATED | Firefox extension approvals; tighter custom-domain limits | v0.2.181 |
| §4.2 freenet: links | UPDATED | Links use the address from your config; offline node says "not connected" after about 15 s | v0.2.181 |
| §5 Service | UPDATED | `service disable` works on Windows (Local AppData); `service disable --system` keeps a system node off | v0.2.181 |
| §6.2 Options | UPDATED | Minimum connections is 25, as `--help` now says | v0.2.181 |
| §8 Signals | UPDATED | macOS and Windows wrappers restart an exit 0 nobody asked for | v0.2.181 |
| §10 Diagnostic reports | UPDATED | Reports say why logs are missing | v0.2.181 |
| §11.1 Node won't start | UPDATED | A node that exits on its own is restarted on macOS and Windows | v0.2.181 |
| §11.2 Port in use | UPDATED | Same-version orphans reaped on exit 43; your own LaunchAgent spared; 45 s grace | v0.2.181 |
| §11.5 Resource errors | UPDATED | Cached results limited by bytes | v0.2.181 |
| §11.6 Disk usage growing | UPDATED | Contract code freed when it fills the disk budget; no pointless shedding | v0.2.181 |
| §14.2 After a bad update | UPDATED | Port-conflict loops check for updates too | v0.2.181 |
| §16 Secrets | UPDATED | Moved River rooms and Delta sites show up in a node that already had data | v0.2.181 |
| Appendix B File locations | UPDATED | Windows config and data directories are under %LOCALAPPDATA% | v0.2.181 |
| Appendix C Exit codes | UPDATED | Exit 0 restarted by wrappers when not requested | v0.2.181 |

**Revision 1.40 delta ledger** (historical — these badges are no longer shown
inline; kept so each edition's changes stay on the record):

| Section | Badge | Change | Driver |
|---|---|---|---|
| §2.2 Recommended install | UPDATED | runit service support (`service install --system` on runit); install.sh loop runs one update check on exit 47 | v0.2.180 |
| §2.3 Desktop apps | UPDATED | Windows installer no longer wipes the user PATH when it cannot read it | v0.2.180 |
| §4.1 App permissions | UPDATED | Browser extensions can request app grants through the same consent page | v0.2.180 |
| §4.2 freenet: links | UPDATED | Updates spread sooner after a subscribe answered from a stranded copy | v0.2.180 |
| §8 Signals | UPDATED | runit among the supervisors; runit and the loop update once on exit 47 | v0.2.180 |
| §11.2 Port in use | UPDATED | Verified orphan reaper replaces `pkill -f` on macOS, the tray and `service doctor` | v0.2.180 |

**Revision 1.39 delta ledger** (historical — these badges are no longer shown
inline; kept so each edition's changes stay on the record):

| Section | Badge | Change | Driver |
|---|---|---|---|
| §2.2 Recommended install | UPDATED | install.sh explains a missing systemd; working sudo hints; faster install.ps1 | v0.2.179 |
| §3 Dashboard | UPDATED | Failures no longer muted as "(normal)" under the gateway-only or blocked-NAT warning | v0.2.179 |
| §4.1 App permissions | UPDATED | Compiler working memory freed after each WASM compile | v0.2.179 |
| §6.2 Options | UPDATED | Unfinished transaction records swept after 10 minutes | v0.2.179 |
| §8 Signals | UPDATED | New exit code 47 (a non-Freenet program on the port at start-up) | v0.2.179 |
| §10 Diagnostic reports | UPDATED | More path forms and your user name redacted as `<user>` | v0.2.179 |
| §11.2 Port in use | UPDATED | Exit 47 for another program; exit 1 with a hint naming the holder when the port is taken after the check | v0.2.179 |
| §11.4 No peers | UPDATED | Gateway keys accepted in base58 as well as hex | v0.2.179 |
| §11.6 Disk usage growing | UPDATED | Less eviction churn at the unsubscribed-contract limit; app updates to a missing contract fetched and applied | v0.2.179 |
| §11.9 Changes don't reach others | UPDATED | Small updates pass a contract's broadcast budget debt | v0.2.179 |
| Part VIII Uninstalling | UPDATED | sudo purge removes the service user's data; uninstall hints fixed | v0.2.179 |
| Appendix C Exit codes | UPDATED | Exit code 47 added; exit 1 for a late port conflict | v0.2.179 |

**Revision 1.38 delta ledger** (historical — these badges are no longer shown
inline; kept so each edition's changes stay on the record):

| Section | Badge | Change | Driver |
|---|---|---|---|
| §2.2 Recommended install | UPDATED | install.sh verifies with `ssh-keygen` when OpenSSL 3 is missing; loud "NOT verified" warning otherwise | v0.2.178 |
| §3 Dashboard | UPDATED | Version-mismatch advice no longer tells everyone to `cargo install` | v0.2.178 |
| §4 Using applications | UPDATED | Apps can unsubscribe and free a subscription slot | v0.2.178 |
| §4.1 App permissions | UPDATED | Per-app location consent (while open / always / deny), revocable at `/permission/apps` | v0.2.178 |
| §6.2 Options | UPDATED | Telemetry opt-in (default off) over HTTPS; upgrade turns it off for most nodes; installer prompt and dashboard card | v0.2.178 |

**Revision 1.37 delta ledger** (historical — these badges are no longer shown
inline; kept so each edition's changes stay on the record):

| Section | Badge | Change | Driver |
|---|---|---|---|
| §2.2 Recommended install | UPDATED | Installer leads with "Freenet service started", prints the full binary path and the real install dir | v0.2.177 |
| §3 Dashboard | UPDATED | First-run wording: "Freenet: N peers" tab title, IP-visibility and NAT notes | v0.2.177 |
| §4 Using applications | UPDATED | Streaming uploads queued per client (4 running, 64 waiting); delegate output and unregister scoped per app | v0.2.177 |
| §5 Service | UPDATED | `freenet service report` asks before uploading (`-y` for unattended) | v0.2.177 |
| §6.1 Where things live | UPDATED | `freenet local` keeps its own `local/config.toml` and cannot move the service | v0.2.177 |
| §6.2 Options | UPDATED | `--telemetry-enabled=true` or `=false` and its precedence; QUIC loss filter on a 10% share; stall WARN names the peer | v0.2.177 |
| §10 Diagnostic reports | UPDATED | Upload needs confirmation; config redacted; `--local` files mode 0600 | v0.2.177 |
| §11.4 No peers | UPDATED | Shared `config.toml` problem limited to nodes before v0.2.177 | v0.2.177 |
| §11.6 Disk usage growing | UPDATED | Contract log rate limits; 256 KiB parameter limit counted in disk use; evicted WASM files removed; damaged index rows skipped | v0.2.177 |
| §11.7 App parts missing | UPDATED | Not-found backoff for GET and SUBSCRIBE after 3 misses | v0.2.177 |
| §16 Secrets | UPDATED | 64 MiB per-delegate secret quota (`local-delegate-secret-quota`) | v0.2.177 |
| §17 Storage tuning | UPDATED | Compile helper memory floor scales with compile threads (2.35–2.78 GiB) | v0.2.177 |
| §18 Developer | UPDATED | Keep contract parameters at or under 256 KiB | v0.2.177 |
| Appendix A CLI reference | UPDATED | `freenet service report [-y]` | v0.2.177 |

**Revision 1.36 delta ledger** (historical — these badges are no longer shown
inline; kept so each edition's changes stay on the record):

| Section | Badge | Change | Driver |
|---|---|---|---|
| §1.1 Pieces | UPDATED | Dashboard opens on Apps; status moved to the Diagnostics tab | v0.2.175 |
| §2.1 System requirements | UPDATED | Desktop peers cap hosted disk at 5 GiB; gateways and hosted servers 32 GiB | v0.2.175 |
| §2.2 Recommended install | UPDATED | Linux service starts right away; latest release found via redirect; `SHELL`-unset and hint fixes | v0.2.175 |
| §3 Dashboard | UPDATED | Apps and Diagnostics tabs; per-peer byte counts start fresh; joins through full or strict-NAT neighbours | v0.2.175; v0.2.176 |
| §4 Using applications | UPDATED | Restored delegate subscriptions on hosted contracts skip the warm-up and the 512 cap | v0.2.176 |
| §4.1 Background permission | UPDATED | 4 GiB delegate address-space reservation; large downloads retried via another peer | v0.2.175; v0.2.176 |
| §4.2 freenet: links | UPDATED | Handler registered for the `--system` service user on desktops, never as root | v0.2.175 |
| §6.1 Where things live | UPDATED | `config.toml` keeps only chosen settings (`config-format = 3`) | v0.2.175 |
| §6.2 Options | UPDATED | 5/32 GiB `--max-hosting-disk` defaults; saved-setting notes; join, lookup and transport hardening | v0.2.175; v0.2.176 |
| §7 Health check | UPDATED | Step 5 points to the Diagnostics tab | v0.2.175 |
| §8 Signals | UPDATED | Tray and menu-bar apps ignore probation markers over an hour old | v0.2.175 |
| §11.6 Disk usage growing | UPDATED | Compaction after shrink; 16,384 unsubscribed-contract bound; gradual shedding; refused-growth counters | v0.2.175; v0.2.176 |
| §11.7 App parts missing | UPDATED | Contract data kept out of logs; large contracts piped through relays; slow-transfer cutoff | v0.2.175; v0.2.176 |
| §11.9 Changes don't reach others | UPDATED | Per-contract broadcast budget is 2% of the upload cap (4–32 KiB/s) | v0.2.175 |
| §13 Auto-update | UPDATED | Opt-out honoured after exit; quick manual updates keep rollback protection; stale probation markers ignored | v0.2.175 |
| §17 Storage tuning | UPDATED | Desktop 5 GiB cap; compile isolation `enforce` by default; faster compiled contracts; bounded internal memory | v0.2.175; v0.2.176 |
| §19.4 OTel export | UPDATED | `freenet.hosting.refused_growth` counter | v0.2.176 |

**Revision 1.35 delta ledger** (historical — these badges are no longer shown
inline; kept so each edition's changes stay on the record):

| Section | Badge | Change | Driver |
|---|---|---|---|
| §3 Dashboard | UPDATED | Dead peer entries no longer hold connection slots ("Removed a ring entry that has no transport") | v0.2.174 |
| §4 Using applications | UPDATED | Large website updates to a hosted contract no longer silently vanish after reporting success | v0.2.174 |
| §6.2 Options | UPDATED | Packet loss priced into routing (`FREENET_ROUTING_LOSS_PRICING`, on by default); late failed dial no longer drops a live peer | v0.2.174 |
| §8 Signals | UPDATED | New exit code 46 (update checker died; restarted, never a rollback); exit 0 no longer hides it | v0.2.174 |
| §11.1 Node won't start | UPDATED | Update checks no longer blocked by a timestamp from a clock change | v0.2.174 |
| §11.2 Service limits | UPDATED | systemd MemoryMax sized per machine: 3/4 of RAM, 2–4 GiB | v0.2.174 |
| §11.4 No peers | UPDATED | Empty `gateways.toml` now warns and is never written by Freenet | v0.2.174 |
| §11.6 Disk usage growing | UPDATED | Compile cache pruned before contracts under tight disk; disk budget lowered only after ~3 minutes | v0.2.174 |
| §11.7 App parts missing | UPDATED | PUT outcome `delta_too_large` documented | v0.2.174 |
| §14.2 After a bad update | UPDATED | Unwritable lockout files replaced instead of blocking the lockout | v0.2.174 |
| §17 Storage tuning | UPDATED | Compile-isolation `enforce` advice matched to the per-machine MemoryMax | v0.2.174 |
| §19.4 OTel export | UPDATED | Fair contract-loop scheduling; two new queue metrics | v0.2.174 |
| Appendix C Exit codes | UPDATED | Exit code 46 added | v0.2.174 |

**Revision 1.34 delta ledger** (historical — these badges are no longer shown
inline; kept so each edition's changes stay on the record):

| Section | Badge | Change | Driver |
|---|---|---|---|
| §2.1 System requirements | UPDATED | Hosted state follows the disk budget (up to 32 GiB), not one eighth of RAM | v0.2.173 |
| §3 Dashboard | UPDATED | Faster rejoin after restart or sleep; governance view removed | v0.2.173 |
| §4 Using applications | UPDATED | Readable Flatbuffers errors, delegate backoff, admission-lane refusals; fewer duplicate delegate ERROR lines | v0.2.173 |
| §4.1 Background permission (relay/PUT notes) | UPDATED | Failed chunked uploads retried on another first peer instead of a false success | v0.2.173 |
| §4.2 freenet: links | UPDATED | Complete cached copies served before the node joins | v0.2.173 |
| §6.2 Options | UPDATED | `--max-hosting-storage` follows the disk budget; `--hosting-mem-share` deprecated and ignored (WARN); large-transfer telemetry; QUIC stall messages | v0.2.173 |
| §11.6 Disk usage growing | UPDATED | One five-limit hosting decision replaces LRU, idle-TTL and governance eviction; relays may decline to keep a PUT | v0.2.173 |
| §11.7 App parts missing | UPDATED | Large apps load on first open through one shared download with progress | v0.2.173 |
| §17 Storage tuning | UPDATED | State storage may grow to 32 GiB after upgrading; desktop hosting RAM sized from host RAM; how to keep the old footprint | v0.2.173 |

**Revision 1.33 delta ledger** (historical — these badges are no longer shown
inline; kept so each edition's changes stay on the record):

| Section | Badge | Change | Driver |
|---|---|---|---|
| §2.3 Desktop apps | UPDATED | Windows installer verifies fdev signature and checksum before installing it | v0.2.172 |
| §2.6 Docker | UPDATED | Gateway image built from the verified release binary and run as non-root (uid 1000) | v0.2.172 |
| §3 Dashboard | UPDATED | Home (1 MB/s) is the default for peers; Unlimited saves `total_bandwidth_limit = 0`; new dashboard design | v0.2.172 |
| §4 Using applications | UPDATED | Address bar stays in step with Back and Forward | v0.2.172 |
| §4.1 Background permission (hosted notes) | UPDATED | Web apps on custom domains; active-user cap with a busy page on hosted nodes | v0.2.172 |
| §6.2 Options | UPDATED | Default 1 MB/s node-wide upload cap on regular peers; updated `bandwidth-limit` warning; post-quantum QUIC key exchange; `--max-blocking-threads` note | v0.2.172 |
| §10 Diagnostic reports | UPDATED | Corporate-proxy note: updates now trust the OS certificate store too | v0.2.172 |
| §11.6 Disk usage growing | UPDATED | Idle contracts kept 7 days; closer co-host must be connected 6 hours | v0.2.172 |
| §11.7 App parts missing | UPDATED | Archives up to 16,384 entries, 64 levels deep; fdev refuses over-limit sites; 64 KiB signature metadata | v0.2.172 |
| §11.9 Changes don't reach others | UPDATED | Under-connected relays forward PUTs; relay GET deadlines scale with hops | v0.2.172 |
| §13 Auto-update | UPDATED | Minimum compatible version v0.2.157; hybrid Ed25519 + ML-DSA-87 release signatures; OS root certificates trusted | v0.2.172 |
| §16 Secrets | UPDATED | KEK-mismatch detection with `kek-status` / `kek-reset`; unauthenticated blobs never overwritten; snapshot disk use capped | v0.2.172 |
| §17 Storage tuning | UPDATED | Desktop memory profile (64 MiB module cache on peers); fewer runtime threads; mimalloc / jemalloc tuning | v0.2.172 |
| Appendix A CLI reference | UPDATED | `freenet secrets` subcommands renamed to the `kek-*` set | v0.2.172 |

**Revision 1.32 delta ledger** (historical — these badges are no longer shown
inline; kept so each edition's changes stay on the record):

| Section | Badge | Change | Driver |
|---|---|---|---|
| §2.2 Recommended install | UPDATED | install.sh / install.ps1 require SHA256SUMS.txt.sig and verify it when OpenSSL 3 is present; warn and skip otherwise | v0.2.171 |
| §6.2 Options | UPDATED | Native QUIC joins follow the gateway restart ramp; the 10-minute gateway pause starts only after a UDP fallback; quic-max-paths and the crash breaker cover native connections | v0.2.171 |
| §10 Diagnostic reports | UPDATED | Corporate-proxy note: signatures are now mandatory, but updates still trust only the bundled certificates | v0.2.171 |
| §11.9 Changes don't reach others | UPDATED | Per-contract broadcast byte budget slows large, frequently republished contracts | v0.2.171 |
| §13 Auto-update | UPDATED | A release without SHA256SUMS.txt.sig is refused and retried after the cooldown | v0.2.171 |

**Revision 1.31 delta ledger** (historical — these badges are no longer shown
inline; kept so each edition's changes stay on the record):

| Section | Badge | Change | Driver |
|---|---|---|---|
| §2.3 Desktop apps | UPDATED | Running a newer freenet.exe from outside the install folder upgrades the installed copy (up to 3 replace tries) | v0.2.170 |
| §3 Dashboard | UPDATED | Dashboard cannot be framed by other sites; an app with 1024 unread replies is disconnected | v0.2.170 |
| §4.1 Background permission (hosted limits) | UPDATED | Per-user tracking capped at 100,000 users and app tokens at 10,000 | v0.2.170 |
| §6.2 Options | UPDATED | Code-hash-first GET/PUT: contract code is not re-sent to peers that already have it | v0.2.170 |
| §11.6 Disk usage growing | UPDATED | A damaged event-log tail is truncated; aborted requests are released so a retry runs fresh | v0.2.170 |
| §11.9 Changes don't reach others | UPDATED | Plumtree pruning trims duplicate UPDATE fan-out, falling back to a full send | v0.2.170 |
| §13 Auto-update | UPDATED | Atomic swap on Linux/macOS (no freenet.old); Windows moves a locked backup aside instead of failing | v0.2.170 |

**Revision 1.30 delta ledger** (historical — these badges are no longer shown
inline; kept so each edition's changes stay on the record):

| Section | Badge | Change | Driver |
|---|---|---|---|
| §3 Dashboard | UPDATED | Live upload-limit control (presets and Custom), saved to config.toml; Today / This month transfer totals | v0.2.169 |
| §4.1 Background permission (PUT notes) | UPDATED | Related-contract state for a PUT comes from the node's own store or its own fetch | v0.2.169 |
| §6.2 Options | UPDATED | Peers default to 64 connections (persisted 200 migrated); zstd wire compression between v0.2.169+ peers; telemetry events carry the node's peer id | v0.2.169 |
| §11.4 No peers | UPDATED | Bogus or spoofed observed addresses are ignored with a WARN | v0.2.169 |
| §11.6 Disk usage growing | UPDATED | Idle contracts are evicted proactively once the closest co-hosts confirm they hold them | v0.2.169 |

**Revision 1.29 delta ledger** (historical — these badges are no longer shown
inline; kept so each edition's changes stay on the record):

| Section | Badge | Change | Driver |
|---|---|---|---|
| §4.1 Background permission (relay and PUT notes) | UPDATED | Relay admission also covers probes and subscribes; a relay that stored the contract reports PUT success when its forward is lost | v0.2.168 |
| §6.2 Options | UPDATED | 6 h native-connect stop removed (each failure falls back to UDP for that connection only); `compile-isolation` (off / dry-run / enforce) | v0.2.168 |
| §8 Reading the signals | UPDATED | Log-line notes refreshed for v0.2.168 | v0.2.168 |
| §11.1 Won't start | UPDATED | macOS wrapper backs off fast crashes and exit-42 loops (10 s doubling to 5 min, gives up after 50) | v0.2.168 |
| §11.2 Port in use / service | UPDATED | Linux system installs set correct ownership and unit permissions under umask 077 | v0.2.168 |
| §11.3 Stuck on old version | UPDATED | Updater refuses a binary whose version or release tag does not match | v0.2.168 |
| §11.6 Disk usage growing | UPDATED | Failed contract PUTs roll back WASM blobs and disk charges | v0.2.168 |
| §11.7 App parts missing | UPDATED | PUT retries a dead first hop (up to 3); PUT hop decisions logged at INFO with peer IPs; archive permissions normalized | v0.2.168 |
| §17 Storage tuning | UPDATED | Compile-isolation banners; telemetry uploads gzip-compressed | v0.2.168 |
| Appendix C Exit codes | UPDATED | Permission and service-user notes for system installs | v0.2.168 |

**Revision 1.28 delta ledger** (historical — these badges are no longer shown
inline; kept so each edition's changes stay on the record):

| Section | Badge | Change | Driver |
|---|---|---|---|
| §3 Dashboard / first run | UPDATED | First join uses QUIC when the gateway supports it, otherwise UDP | v0.2.167 |
| §4.1 Background permission (contract/delegate limits) | UPDATED | Blocking host-call time no longer counts against the guest budget; worst case about 12.5 s per execution | v0.2.167 |
| §6.2 Options | UPDATED | QUIC-native connects for all eligible pairs; gateway joins native when marked (10 min cooldown after a failure); prefer gateways admit unknown QUIC joiners; opt out with shadow/off | v0.2.167 |
| §11.2 Port in use / service | UPDATED | An OOM-killed helper process no longer restarts the node (`OOMPolicy=continue`); hand-edited units need the change | v0.2.167 |
| §11.4 No peers | UPDATED | A public address is kept when a gateway on the same LAN reports a private one | v0.2.167 |
| §11.7 App parts missing | UPDATED | First hops of a GET that ends NotFound are logged at INFO, including peer IP addresses (rate-limited) | v0.2.167 |
| §11.9 Changes don't reach others | UPDATED | A relay holding the contract serves it at HTL 0 instead of "not found" | v0.2.167 |
| §16 Secrets | UPDATED | Secret reads that fail on a present blob are counted and logged at WARN | v0.2.167 |

**Revision 1.27 delta ledger** (historical — these badges are no longer shown
inline; kept so each edition's changes stay on the record):

| Section | Badge | Change | Driver |
|---|---|---|---|
| §2.6 Docker | UPDATED | `latest` and `0.2` never move to an older release; left in place if the release list cannot be read | v0.2.165 |
| §3 Dashboard | UPDATED | No "update required" when an older peer refuses you; mismatch hints use only well-formed gateway versions | v0.2.165 |
| §6.2 Options | UPDATED | A direct-QUIC send whose stream did not open is retried instead of dropped | v0.2.165 |
| §11.9 Changes don't reach others | UPDATED | GET replies are hosted and counted only when accepted and matching the request | v0.2.165 |
| §13 Auto-update | UPDATED | After 3 bootstrap rounds with no connection, the node checks GitHub (at most hourly) | v0.2.166 |

**Revision 1.26 delta ledger** (historical — these badges are no longer shown
inline; kept so each edition's changes stay on the record):

| Section | Badge | Change | Driver |
|---|---|---|---|
| §4.1 Background permission | UPDATED | Background runs can message other delegates (up to 16 hops per run), without a separate prompt | v0.2.164 |
| §6.2 Options | UPDATED | QUIC-native connects for about 25% of v0.2.164 peer pairs (6 h stop after 3 failures; gateways unchanged); a panic inside quinn now takes QUIC down, not the node | v0.2.164 |
| §11.4 No peers | UPDATED | A joiner's retry is no longer refused by its own earlier score; false ring/transport desync ERROR on a joiner's gateway connection removed | v0.2.164 |
| §11.9 Changes don't reach others | UPDATED | Bounded memory for outbound GET responses; the node verifies your own updates reached co-hosts and repairs them | v0.2.164 |
| §16 Secrets | UPDATED | A failed secret read now fails the delegate call instead of returning "not found" | v0.2.164 |

**Revision 1.25 delta ledger** (historical — these badges are no longer shown
inline; kept so each edition's changes stay on the record):

| Section | Badge | Change | Driver |
|---|---|---|---|
| §4.1 Background permission (hosted-mode notes) | UPDATED | Per-user operation burst 100 → 500 (River's startup no longer refused); refusals name the contract or delegate | v0.2.163 |
| §6.2 Options | UPDATED | Startup warning when legacy UDP tuning settings are set; they still work but a future release ignores them | v0.2.163 |

**Revision 1.24 delta ledger** (historical — these badges are no longer shown
inline; kept so each edition's changes stay on the record):

| Section | Badge | Change | Driver |
|---|---|---|---|
| §3 Dashboard | UPDATED | Download totals and per-peer received bytes now include QUIC traffic, so totals jump after upgrading | v0.2.162 |
| §11.4 No peers | UPDATED | Pending joiners held to a transient-connection budget (2,048, at most 128 per address or /64); oldest pending evicted under load | v0.2.162 |
| §11.7 App parts missing | UPDATED | Unpack limits raised to 256 MiB total and 128 MiB per file (supersedes rev 1.23's 48/32 MiB); 512 MiB unpacked-app cache, 4 unpacks at once; refusals explained to visitor and publisher; new log strings | v0.2.162 |

**Revision 1.23 delta ledger** (historical — these badges are no longer shown
inline; kept so each edition's changes stay on the record):

| Section | Badge | Change | Driver |
|---|---|---|---|
| §4.1 Background permission (contract and delegate notes) | UPDATED | Priority admission queues (local 2,048 / relay 1,024 / background 256), relay caps 256 per address and 4,096 node-wide, overloaded-relay redirects; host functions bound to the calling instance | v0.2.161 |
| §11.7 App parts missing | UPDATED | App archives refused over 100 MiB compressed, 48 MiB unpacked, 32 MiB per file or 4,096 entries; pages over 16 MiB not served | v0.2.161 |
| §11.9 Changes don't reach others | UPDATED | Second cause of large transfers failing after days of uptime fixed (one process-wide stream-id counter) | v0.2.161 |
| §17 Storage tuning | UPDATED | `--max-hosting-storage` now holds: update growth counted, eviction reclaims disk under load | v0.2.161 |

**Revision 1.22 delta ledger** (historical — these badges are no longer shown
inline; kept so each edition's changes stay on the record):

| Section | Badge | Change | Driver |
|---|---|---|---|
| §6.2 Options | UPDATED | Unset `transport-quic` = `prefer` on every platform; crash breaker by role (peers on every platform trip after two QUIC-panic runs under 10 min, 24 h; gateways 15 min doubling to 4 h; supervised gateways exit 42 to restore QUIC); startup telemetry report adds commit, dirty flag and `auto_update_state` | v0.2.160 |
| §11.9 Changes don't reach others | UPDATED | Large transfers over UDP no longer silently fail after days of uptime; broadcasts of states ≥ 4 MiB use bounded memory, at most 2 at a time | v0.2.160 |
| Appendix C Exit codes | UPDATED | Exit 42 also means a gateway restarting to restore QUIC | v0.2.160 |

**Revision 1.21 delta ledger** (historical — these badges are no longer shown
inline; kept so each edition's changes stay on the record):

| Section | Badge | Change | Driver |
|---|---|---|---|
| §6.2 Options | UPDATED | QUIC data ramp started 2026-11-16 02:30 UTC (5% → 100% over 24 h), so stock nodes send data on QUIC; QUIC memory now lowers the connection limit on small hosts by default; a crash-breaker trip moves data back to UDP; quiet QUIC paths that still have UDP are kept up to 120 s | v0.2.158, v0.2.159 |
| §11.9 Changes don't reach others | UPDATED | A per-contract merge budget (600-update burst, one every 50 ms) replaces the merge freeze, with its log line and dashboard tiles | v0.2.158 |

**Revision 1.20 delta ledger** (historical — these badges are no longer shown
inline; kept so each edition's changes stay on the record):

| Section | Badge | Change | Driver |
|---|---|---|---|
| §4.1 Background apps | UPDATED | Caps on error text and delegate results from app code; guest memory offsets validated; delegate requests served off the contract loop with a 128-request lane | v0.2.157 |
| §6.2 Options | UPDATED | Unset `transport-quic` = `prefer` on Linux, macOS and Windows; release data share still 0 with a switchable one-day ramp; opt-outs; `off` deprecated; Windows breaker counts only QUIC panics; QUIC memory counts toward the connection limit; resends held to half the cap under `total-bandwidth-limit`; stricter `Host`/`Origin` checks | v0.2.157 |
| §11.4 No peers | UPDATED | gw3.freenet.org added to the built-in fallback gateways | v0.2.157 |
| §11.9 Changes don't reach others | NEW | Update propagation skips and stalls are now logged at info level; how to read them | v0.2.157 |
| §14.2 After a bad update | UPDATED | A locked-out node spends its daily retry only on a check that runs; a crash-looping node can update itself on Windows and macOS | v0.2.157 |

**Revision 1.19 delta ledger** (historical — these badges are no longer shown
inline; kept so each edition's changes stay on the record):

| Section | Badge | Change | Driver |
|---|---|---|---|
| §3 First run | UPDATED | First-start gateway fetch falls back to the cache plus the gateways built into the binary | v0.2.156 |
| §4.1 Background apps | UPDATED | User-approved grants let native (desktop) programs use an app's delegate, revocable, at most 64; hosted visitors are told where their data is kept and how to install Freenet | v0.2.156 |
| §6.2 Options | UPDATED | QUIC paced at the bandwidth limits; one fair queue under `total-bandwidth-limit` with no isolation between connections; `total-bandwidth-limit = 0` fixed; long broadcasts no longer resent after a needless timeout; `prefer` nodes carry data over QUIC (release share still 0) | v0.2.156 |
| §11.4 No peers | UPDATED | Bad gateway entries and unresolvable addresses are skipped with a warning; built-in fallback gateways when the index is down; startup fails only when no gateway is usable | v0.2.156 |

**Revision 1.18 delta ledger** (historical — these badges are no longer shown
inline; kept so each edition's changes stay on the record):

| Section | Badge | Change | Driver |
|---|---|---|---|
| §2.3 Desktop apps | UPDATED | macOS 26: the menu bar icon shows again; an old Launch at Login entry is repaired by itself | v0.2.155 |
| §4.1 Background apps | UPDATED | Clients may send delegates only application messages; node-only kinds are refused with an error | v0.2.155 |
| §6.2 Options | UPDATED | Unset `transport-quic` now means `shadow` on Linux and macOS (`off` elsewhere), so the crash breaker is armed by default there; Windows short-run breaker; `allowed-host` on a loopback bind no longer adds the hostname's addresses | v0.2.155 |

**Revision 1.17 delta ledger** (historical — these badges are no longer shown
inline; kept so each edition's changes stay on the record):

| Section | Badge | Change | Driver |
|---|---|---|---|
| §4.1 Background apps | UPDATED | Delegate unregistration, context and hosted runs are scoped to their user on hosted nodes; tokenless clients there now get 403 | v0.2.150 |
| §6.2 Options | UPDATED | Streams served in order under `total-bandwidth-limit`; `bandwidth-limit` kept on every rate update and its real default (1,250,000 B/s) stated; one paragraph on the off-by-default QUIC switches, `quic-max-paths`, `quic-data-percent` and the 24 h crash breaker | v0.2.149, v0.2.152 |
| §13 Auto-update | UPDATED | A failed release download puts the release on a cooldown (≈1 h, then ≈2 h); the third failure in a row exits 42 for the updater; 320 MiB per 24 h download budget; `freenet service report` status line | v0.2.149 |
| §14.2 After a bad update | UPDATED | The lockout's daily retry also waits for the cooldown and the download budget | v0.2.149 |
| §18 Developer | UPDATED | `fdev verify-merge` checks newest states first, reports what it skips, bounded `--max-states-paired` | v0.2.153 |

**Revision 1.16 delta ledger** (historical — these badges are no longer shown
inline; kept so each edition's changes stay on the record):

| Section | Badge | Change | Driver |
|---|---|---|---|
| §6.2 Options | UPDATED | `total-bandwidth-limit` documented for the first time: a node-wide egress cap on all UDP traffic (opt-in, default unset); `min-bandwidth-per-connection` is a floor inside it; 0 is ignored; stall warnings and their remedies | v0.2.148 |
| §11.3 Stuck on an old version | UPDATED | Malformed or undecodable peer packets no longer panic the receive path; the one-per-connection warning, and what it suggests when many peers trigger it | v0.2.148 |

**Revision 1.15 delta ledger** (historical — these badges are no longer shown
inline; kept so each edition's changes stay on the record):

| Section | Badge | Change | Driver |
|---|---|---|---|
| §4 Using applications | UPDATED | App push registrations live as long as the tab's connection (no 30-minute cutoff; 128-tab cap per delegate behind a reverse proxy); a lost summary-first PUT probe now times out in ≤ ~15 s instead of ~1.5–2.5 min | v0.2.147 |
| §18 Developer | UPDATED | `fdev verify-merge` / "Merge laws" card: associativity reported only when the two groupings do not converge within 4 heal passes; earlier flags on capped contracts likely false positives | v0.2.147 |

**Revision 1.14 delta ledger** (historical — these badges are no longer shown
inline; kept so each edition's changes stay on the record):

| Section | Badge | Change | Driver |
|---|---|---|---|
| §4.2 `freenet:` links | UPDATED | Subscriptions made through the bootstrap gateway are renewed through the ring once joined (retry every 2 min), so an app opened at startup no longer goes quiet for several minutes | v0.2.146 |
| §8 Reading the signals | UPDATED | Exit code 42 also means "network listener stopped", not only "update me" | v0.2.146 |
| §11.1 Keeps stopping | UPDATED | Routine receive errors (e.g. Windows WSAEMSGSIZE/WSAENETRESET) no longer stop the listener; the log lines, the rate limit, and when it still exits | v0.2.146 |
| §11.8 Old app version | NEW | App HTML served with `Cache-Control: no-store`, so a normal reload gets the current version; assets are not covered — hard reload | v0.2.146 |
| Appendix C Exit codes | UPDATED | Exit 42 row matches §8 | v0.2.146 |

**Revision 1.13 delta ledger** (historical — these badges are no longer shown
inline; kept so each edition's changes stay on the record):

| Section | Badge | Change | Driver |
|---|---|---|---|
| §3 Dashboard | UPDATED | Data Transfer card gains "Transfer rate, last minute": 60 s of upload/download at 1 s resolution, "as of N s ago" when stale, local-only | v0.2.145 |
| §4.2 `freenet:` links | UPDATED | An app link opened while the node is connecting stays on the app's address and retries for up to 2 minutes instead of falling to the dashboard after 3 s | v0.2.145 |
| §11.4 No peers | UPDATED | New check: a stored loopback `network-address` left by `freenet local` is now ignored and rewritten on non-gateway nodes; how to keep a deliberate loopback bind | v0.2.145 |
| §19.4 OTel export | UPDATED | Two bootstrap gauges: time to first ring connection, and join attempts before it (gateway behaviour stated) | v0.2.145 |

**Revision 1.12 delta ledger** (historical — these badges are no longer shown
inline; kept so each edition's changes stay on the record):

| Section | Badge | Change | Driver |
|---|---|---|---|
| §11.2 Port already in use | UPDATED | systemd start-up check now stops an orphaned `freenet network` of the same user whatever its version (separately configured instances and other services' nodes spared); existing units refreshed by the next update | v0.2.144 |
| §11.6 Disk usage growing | UPDATED | "Disk used" tooltip lists the measured database file (with its excess over state) and the shared webapp cache, neither of which counts against the disk budget | v0.2.144 |

**Revision 1.11 delta ledger** (historical — these badges are no longer shown
inline; kept so each edition's changes stay on the record):

| Section | Badge | Change | Driver |
|---|---|---|---|
| §3 Dashboard | UPDATED | Peer page states "No measurable difference between your peers' …" instead of charting a ranking the node has not learned | v0.2.143 |
| §10 Diagnostic reports | UPDATED | Reports upload to `telemetry.freenet.org`; report upload alone also trusts the OS certificate store, so it works behind TLS-inspecting proxies while updates do not; failed uploads now name the `--local` fallback | v0.2.143 |
| §13 Auto-update | UPDATED | Release downloaded and cached before exit 42 (up to 2 h, resumable, re-verified at install), fixing the slow-link restart loop; `min-compatible-version` floor raised to v0.2.122, refusing v0.2.120–0.2.121 | v0.2.143 |

**Revision 1.10 delta ledger** (historical — these badges are no longer shown
inline; kept so each edition's changes stay on the record):

| Section | Badge | Change | Driver |
|---|---|---|---|
| §3 Dashboard | UPDATED | Peer pages redesigned around what the node learned about each peer versus distance alone and versus other peers; network-wide prediction quality, including the skill score, moved to new `/routing`. Replaces this section's rev 1.4 description of the skill score as the peer page's headline | v0.2.142 |
| §6.2 Options | UPDATED | `FREENET_ROUTING_HIERARCHICAL` is obsolete and inert (legacy routing stack removed), replacing the now-false "set to 0 to fall back"; warning that `FREENET_ROUTING_FALLBACK_ISOTONIC` is an emergency fallback, not the old router | v0.2.142 |

**Revision 1.9 delta ledger** (historical — these badges are no longer shown
inline; kept so each edition's changes stay on the record):

| Section | Badge | Change | Driver |
|---|---|---|---|
| §3 Dashboard | UPDATED | Normal states no longer painted as alarms: the failure count is no longer red at 0, "next to evict" no longer orange far under budget, and a full cache reads "Full is normal here" | v0.2.141 |
| §6.2 Options | UPDATED | `--hosting-mem-share` added: share of the node's memory limit hosting may hold in RAM, default ⅛, floor 64 MiB, warning above 0.5 | v0.2.141; editorial (omission) |
| §17 Tuning | UPDATED | RAM side of hosting measured rather than estimated at 1 MiB per contract, sized against the cgroup-aware memory limit, independent of the disk dial; corrects this section's earlier claim of live measurement since v0.2.126 | v0.2.141; editorial (correction) |

**Revision 1.8 delta ledger** (historical — these badges are no longer shown
inline; kept so each edition's changes stay on the record):

| Section | Badge | Change | Driver |
|---|---|---|---|
| §2.7 Nix | UPDATED | NixOS module `services.freenet-node` and its options; the trap that `services.freenet` is nixpkgs' alias for Hyphanet; keep the service user's `home`, or crash-loop rollback is silently off; `STATE_DIRECTORY` fallback and the manual-update invocation that needs it | v0.2.140 |
| §4.2 Opening `freenet:` links | NEW | Link handler registration per platform (never replaces a handler you chose), opt-out that sticks, and what a hostile link cannot do: fixed local host and port, no shell, never starts a stopped node | v0.2.140 |
| §14.2 After a bad update | UPDATED | The auto-update lockout after three consecutive failures, previously undocumented here and previously permanent, now retries at most daily; `freenet update` resets it; the usual cause | v0.2.140; editorial (omission) |
| Appendix A | UPDATED | `freenet open`, `freenet service url-handler register/unregister`, and `freenet update` as the lockout reset | v0.2.140 |

**Revision 1.7 delta ledger** (historical — these badges are no longer shown
inline; kept so each edition's changes stay on the record):

| Section | Badge | Change | Driver |
|---|---|---|---|
| §3 Dashboard | UPDATED | The Apps and permissions page gains a link back to the dashboard | v0.2.139 |
| §4.1 Background permission | UPDATED | A granted app may also run on a periodic schedule — same grant re-checked at every fire, same budget, node-imposed bounds (60 s–7 days, four schedules per delegate, one pending fire each), deferral rather than backlog, and nothing carried across a restart | v0.2.139 |
| §18 Developer | UPDATED | `wakeups = [tag = seconds]` in the delegate manifest and `WakeupFired`; why it is declared rather than requested (forward compatibility with older nodes); the bounds to build against; `freenet-stdlib` 0.12.1 | v0.2.139 |

**Revision 1.6 delta ledger** (historical — these badges are no longer shown
inline; kept so each edition's changes stay on the record):

| Section | Badge | Change | Driver |
|---|---|---|---|
| §3 Dashboard | UPDATED | New *Apps and permissions* card linking to `/permission/apps`, where grants are listed and revoked | v0.2.138 |
| §4 Using applications | UPDATED | A reordering race that stranded large transfers is fixed — both fragment/metadata orderings now handled | v0.2.138 |
| §4.1 Background permission | NEW | The node-authored consent-once prompt: granted to the app rather than the delegate, so a delegate update does not re-ask; "Not now" holds for seven days; a dismissal stores nothing; budgets bound unprompted runs; and an explicit statement of what the permission does *not* defend against | v0.2.138 |
| §18 Developer | UPDATED | Delegate manifests (`#[delegate(manifest(...))]`), the `Background` capability, lifecycle events, and the three limits to build against: 8 apps per delegate, budgeted unprompted runs, 64 KiB parameter ceiling for lifecycle delivery | v0.2.138 |

**Revision 1.5 delta ledger** (historical — these badges are no longer shown
inline; kept so each edition's changes stay on the record):

| Section | Badge | Change | Driver |
|---|---|---|---|
| §4 Using applications | UPDATED | Delegate subscriptions survive a restart: persisted and replayed at startup, after a ~15 s warm-up, capped at 4096 stored and 512 re-established per boot, with no migration across a delegate upgrade | v0.2.137 |
| §5 The Service | UPDATED | A restart no longer leaves delegates unsubscribed from the contracts they were following | v0.2.137 |
| §11.7 App loads but parts are missing | NEW | A missing app asset now answers 404 with `Cache-Control: no-store` instead of a 500 carrying an OS error; the permissions/damaged-cache case is distinguishable only from the node's log warning | v0.2.137 |
| §18 Developer | UPDATED | Typed `DelegateError::Missing(key)` for network-mode clients in place of a stringly generic `OperationError`; missing-delegate probes no longer logged at error level | v0.2.137 |

**Revision 1.4 delta ledger** (historical — these badges are no longer shown
inline; kept so each edition's changes stay on the record):

| Section | Badge | Change | Driver |
|---|---|---|---|
| §2.7 Nix | NEW | Nix as a supported deployment path: `freenet-node` self-updates, `freenet` is build-only, and the `overlays.default` trap that puts a non-updating binary on every user's PATH | v0.2.136 |
| §3 Dashboard | UPDATED | Per-peer detail pages with routing-prediction skill scores, negative values labelled in words | v0.2.136 |
| §4 Using applications | UPDATED | Apps may go fullscreen; streaming relay failures reported upstream instead of going silent | v0.2.136 |
| §6.2 Options | UPDATED | `--max-hosting-storage` default corrected to memory ÷ 8 (1 GiB is the cap); `FREENET_ROUTING_HIERARCHICAL` on by default | v0.2.136 |
| §11.2 Port already in use | UPDATED | The single-instance check retries past a dying process's socket, so an immediate restart after a stop no longer fails | v0.2.136 |
| §13 Auto-update | UPDATED | End-of-probation announces the actual outcome, one wording per outcome, and can no longer panic — a failed write could previously have triggered the rollback it was reporting as unnecessary | v0.2.136 |
| §17 Tuning | UPDATED | Two corrections to this manual: the default is memory-derived, not a flat 1 GiB, and the dial governs disk rather than RAM. Adds the headroom rule and a worked example | v0.2.136 |
| §18 Developer | UPDATED | Synchronous delegate contract-write host functions removed — a breaking change for delegates that write contract state | v0.2.136 |

**Revision 1.3 delta ledger** (historical — these badges are no longer shown
inline; kept so each edition's changes stay on the record):

| Section | Badge | Change | Driver |
|---|---|---|---|
| §2.2 Recommended install | UPDATED | SELinux file contexts restored after install; a user-level binary now gets a user-level service | v0.2.135 |
| §4 Using applications | UPDATED | Delegates can GET and SUBSCRIBE over the network; 256-subscription cap evicts the least-recently-notified rather than refusing | v0.2.135 |
| §5 The Service | UPDATED | A deliberate `service stop` / `systemctl stop` is no longer counted as a crash by the rollback detector | v0.2.135 |
| §6.1 Where things live | UPDATED | Exact `config.toml` is loaded directly; the directory is no longer scanned, so a `config.bak.toml` can't be picked up instead | v0.2.135 |
| §13 Auto-update | UPDATED | The two states where crash-loop rollback protection is silently off now warn, and `--quiet` does not suppress them | v0.2.135 |
| §14.2 After a bad update | UPDATED | Check whether rollback was armed before assuming it will save you; manual recovery steps | v0.2.135 |
| §16 Secrets | UPDATED | Delegate WASM gains the wall-clock backstop and panic capture contracts had; delegates parked off the serial loop; secrets decrypted once per read | v0.2.135 |
| §18 Developer | UPDATED | Delegate network GET/SUBSCRIBE, the non-configurable 256 cap and its eviction rule, `freenet-stdlib` 0.10.0 | v0.2.135 |

**Revision 1.2 delta ledger** (historical — these badges are no longer shown
inline; kept so each edition's changes stay on the record):

| Section | Badge | Change | Driver |
|---|---|---|---|
| §1.3 Where to learn more | UPDATED | Community chat is `#freenet-locutus:matrix.org`; the previously listed room was not the project's | v0.2.134 |
| §4 Using applications | UPDATED | Streaming PUTs no longer misreported as failed; locally-stored contracts not suppressed by a transient fetch failure; delegate failures surfaced to the app and delegates notified on initial state install | v0.2.134 |
| §6.2 Options | UPDATED | Telemetry endpoint default moved to `telemetry.freenet.org:4318` with automatic migration of the old value; `--otel-telemetry-enabled` added | v0.2.134 |
| §6.4 Running a gateway | UPDATED | Gateways named by role (`gw1`/`gw2.freenet.org`) in examples, keys, and docs | v0.2.134 |
| §10 Diagnostic reports | UPDATED | Echoed credentials and URL userinfo redacted from logs before a report uploads them | v0.2.134 |
| §12 Getting help | UPDATED | Corrected Matrix room | v0.2.134 |
| §19 Monitoring | NEW | Full section: OTLP metrics exporter — enabling it, endpoint precedence, cleartext-credential refusal, signed-token auth mode, exported instruments and node identity | v0.2.134 |
| Appendix A | UPDATED | Metrics-export invocation added to the quick reference | v0.2.134 |

**Revision 1.1 delta ledger** (historical — these badges are no longer shown
inline; kept so each edition's changes stay on the record):

| Section | Badge | Change | Driver |
|---|---|---|---|
| §2.3 Desktop apps | UPDATED | macOS DMG app with automatic CLI `PATH` setup; Windows binaries Authenticode-signed | v0.2.125/0.2.133; v0.2.131 |
| §2.6 Docker | NEW | Official self-updating container image `ghcr.io/freenet/freenet-core` | v0.2.133 |
| §3 Dashboard | UPDATED | Measured GET success rate, `/contract/{key}` detail pages, OS theme, filterable tables | v0.2.129–0.2.130 |
| §7 Health check | UPDATED | Step 7 warning: compatibility floor makes staying current mandatory | v0.2.133 |
| §11.4 No peers | UPDATED | New first cause: node below the network's minimum compatible version | v0.2.133 |
| §11.6 Disk usage | UPDATED | Logs auto-pruned to 512 MiB, `FREENET_LOG_DIR_MAX_BYTES` override; WASM cache disk-bounded | v0.2.130; v0.2.126 |
| §13 Auto-update | UPDATED | `min-compatible-version` enforced as a hard gate at the transport handshake | v0.2.133 |
| §16 Secrets | UPDATED | Backup-as-a-habit guidance (secrets are the only unrecoverable data) | editorial |
| §17 Tuning | UPDATED | Live-memory-aware hosting budgets, ~2 GiB peer memory cap, disk-headroom-bounded WASM cache | v0.2.126–0.2.127 |
| §18 Developer | UPDATED | `fdev verify-merge` (merge-law verifier, formerly `conformance`) | v0.2.129–0.2.133 |
| Appendix B | UPDATED | macOS `/usr/local/bin` symlinks; Docker `/data` volume paths | v0.2.133 |

**Coverage growth chart** (sections present per revision):

<div class="growth-chart">
<div class="growth-row"><span class="growth-label">rev 1.0</span><span class="growth-bar" style="width:55%">18 sections + 5 appendices</span></div>
<div class="growth-row"><span class="growth-label">rev 1.1</span><span class="growth-bar" style="width:56%">18 sections (+1 subsection) + 5 appendices · 10 updated</span></div>
<div class="growth-row"><span class="growth-label">rev 1.2</span><span class="growth-bar" style="width:57%">19 sections (+4 subsections) + 5 appendices · 7 updated</span></div>
<div class="growth-row"><span class="growth-label">rev 1.3</span><span class="growth-bar" style="width:58%">19 sections + 5 appendices · 8 updated</span></div>
<div class="growth-row"><span class="growth-label">rev 1.4</span><span class="growth-bar" style="width:59%">19 sections (+1 subsection) + 5 appendices · 7 updated, 1 new</span></div>
<div class="growth-row"><span class="growth-label">rev 1.5</span><span class="growth-bar" style="width:60%">19 sections (+2 subsections) + 5 appendices · 3 updated, 1 new</span></div>
<div class="growth-row"><span class="growth-label">rev 1.6</span><span class="growth-bar" style="width:62%">19 sections (+3 subsections) + 5 appendices · 3 updated, 1 new</span></div>
<div class="growth-row"><span class="growth-label">rev 1.7</span><span class="growth-bar" style="width:63%">19 sections (+3 subsections) + 5 appendices · 3 updated</span></div>
<div class="growth-row"><span class="growth-label">rev 1.8</span><span class="growth-bar" style="width:64%">19 sections (+4 subsections) + 5 appendices · 3 updated, 1 new</span></div>
<div class="growth-row"><span class="growth-label">rev 1.9</span><span class="growth-bar" style="width:65%">19 sections (+4 subsections) + 5 appendices · 3 updated</span></div>
<div class="growth-row"><span class="growth-label">rev 1.10</span><span class="growth-bar" style="width:66%">19 sections (+4 subsections) + 5 appendices · 2 updated</span></div>
<div class="growth-row"><span class="growth-label">rev 1.11</span><span class="growth-bar" style="width:67%">19 sections (+4 subsections) + 5 appendices · 3 updated</span></div>
<div class="growth-row"><span class="growth-label">rev 1.12</span><span class="growth-bar" style="width:68%">19 sections (+4 subsections) + 5 appendices · 2 updated</span></div>
<div class="growth-row"><span class="growth-label">rev 1.13</span><span class="growth-bar" style="width:69%">19 sections (+4 subsections) + 5 appendices · 4 updated</span></div>
<div class="growth-row"><span class="growth-label">rev 1.14</span><span class="growth-bar" style="width:70%">19 sections (+5 subsections) + 5 appendices · 4 updated, 1 new</span></div>
<div class="growth-row"><span class="growth-label">rev 1.15</span><span class="growth-bar" style="width:71%">19 sections (+5 subsections) + 5 appendices · 2 updated</span></div>
<div class="growth-row"><span class="growth-label">rev 1.16</span><span class="growth-bar" style="width:73%">19 sections (+5 subsections) + 5 appendices · 2 updated</span></div>
<div class="growth-row"><span class="growth-label">rev 1.17</span><span class="growth-bar" style="width:74%">19 sections (+5 subsections) + 5 appendices · 5 updated</span></div>
<div class="growth-row"><span class="growth-label">rev 1.18</span><span class="growth-bar" style="width:75%">19 sections (+5 subsections) + 5 appendices · 3 updated</span></div>
<div class="growth-row"><span class="growth-label">rev 1.19</span><span class="growth-bar" style="width:76%">19 sections (+5 subsections) + 5 appendices · 4 updated</span></div>
<div class="growth-row"><span class="growth-label">rev 1.20</span><span class="growth-bar" style="width:77%">19 sections (+6 subsections) + 5 appendices · 4 updated, 1 new</span></div>
<div class="growth-row"><span class="growth-label">rev 1.21</span><span class="growth-bar" style="width:78%">19 sections (+6 subsections) + 5 appendices · 2 updated</span></div>
<div class="growth-row"><span class="growth-label">rev 1.22</span><span class="growth-bar" style="width:79%">19 sections (+6 subsections) + 5 appendices · 3 updated</span></div>
<div class="growth-row"><span class="growth-label">rev 1.23</span><span class="growth-bar" style="width:80%">19 sections (+6 subsections) + 5 appendices · 4 updated</span></div>
<div class="growth-row"><span class="growth-label">rev 1.24</span><span class="growth-bar" style="width:81%">19 sections (+6 subsections) + 5 appendices · 3 updated</span></div>
<div class="growth-row"><span class="growth-label">rev 1.25</span><span class="growth-bar" style="width:82%">19 sections (+6 subsections) + 5 appendices · 2 updated</span></div>
<div class="growth-row"><span class="growth-label">rev 1.26</span><span class="growth-bar" style="width:84%">19 sections (+6 subsections) + 5 appendices · 5 updated</span></div>
<div class="growth-row"><span class="growth-label">rev 1.27</span><span class="growth-bar" style="width:85%">19 sections (+6 subsections) + 5 appendices · 5 updated</span></div>
<div class="growth-row"><span class="growth-label">rev 1.28</span><span class="growth-bar" style="width:86%">19 sections (+6 subsections) + 5 appendices · 8 updated</span></div>
<div class="growth-row"><span class="growth-label">rev 1.29</span><span class="growth-bar" style="width:87%">19 sections (+6 subsections) + 5 appendices · 10 updated</span></div>
<div class="growth-row"><span class="growth-label">rev 1.30</span><span class="growth-bar" style="width:88%">19 sections (+6 subsections) + 5 appendices · 5 updated</span></div>
<div class="growth-row"><span class="growth-label">rev 1.31</span><span class="growth-bar" style="width:89%">19 sections (+6 subsections) + 5 appendices · 7 updated</span></div>
<div class="growth-row"><span class="growth-label">rev 1.32</span><span class="growth-bar" style="width:90%">19 sections (+6 subsections) + 5 appendices · 5 updated</span></div>
<div class="growth-row"><span class="growth-label">rev 1.33</span><span class="growth-bar" style="width:91%">19 sections (+6 subsections) + 5 appendices · 14 updated</span></div>
<div class="growth-row"><span class="growth-label">rev 1.34</span><span class="growth-bar" style="width:92%">19 sections (+6 subsections) + 5 appendices · 9 updated</span></div>
<div class="growth-row"><span class="growth-label">rev 1.35</span><span class="growth-bar" style="width:93%">19 sections (+6 subsections) + 5 appendices · 13 updated</span></div>
<div class="growth-row"><span class="growth-label">rev 1.36</span><span class="growth-bar" style="width:95%">19 sections (+6 subsections) + 5 appendices · 17 updated</span></div>
<div class="growth-row"><span class="growth-label">rev 1.37</span><span class="growth-bar" style="width:96%">19 sections (+6 subsections) + 5 appendices · 14 updated</span></div>
<div class="growth-row"><span class="growth-label">rev 1.38</span><span class="growth-bar" style="width:97%">19 sections (+6 subsections) + 5 appendices · 5 updated</span></div>
<div class="growth-row"><span class="growth-label">rev 1.39</span><span class="growth-bar" style="width:98%">19 sections (+6 subsections) + 5 appendices · 12 updated</span></div>
<div class="growth-row"><span class="growth-label">rev 1.40</span><span class="growth-bar" style="width:99%">19 sections (+6 subsections) + 5 appendices · 6 updated</span></div>
<div class="growth-row"><span class="growth-label">rev 1.41</span><span class="growth-bar" style="width:100%">19 sections (+6 subsections) + 5 appendices · 17 updated</span></div>
</div>

*Reading the chart:* each future revision adds a row; the bar length is
proportional to the number of sections, so the chart literally shows the
manual — and the platform — growing. Compare any two revisions via the badges
listed in their rows to see exactly what to re-read.

---

<p class="footer-note">Freenet User Manual rev 1.41 · covers Freenet v0.2.181 ·
maintained in <code>docs/user-manual/</code> of
<a href="https://github.com/freenet/freenet-core">freenet-core</a> ·
online manual: <a href="https://freenet.org/resources/manual/">freenet.org/resources/manual</a></p>
