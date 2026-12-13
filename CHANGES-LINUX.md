# Linux port notes

This tree is a Linux port of [HyunSeob/iphone-cli](https://github.com/HyunSeob/iphone-cli)
v0.1.16 (MIT, see `LICENSE`). Upstream supports macOS and Windows hosts and lists
Linux hosts as out of scope. This document records why, what was changed, and
what is verified vs. still unproven. Nothing here has been published upstream;
this is a local fork prepared for review.

## Why upstream is macOS/Windows-only (REA findings)

The Rust code itself is almost platform-neutral. There is no Linux compile
blocker in the crate or in its `idevice` dependency:

- Platform gating in `src/` is `cfg(unix)` vs `cfg(windows)` (daemon IPC in
  `src/ipc.rs`, `src/client.rs`), plus two `cfg!(target_os = "macos")` spots in
  `src/diagnose.rs` that already have a non-macOS fallback (`uname`/`ip` host
  commands, "macOS unified logs unavailable" note). `windows-sys` is already
  `cfg(windows)` in `Cargo.toml`.
- The `idevice` crate (0.1.68) has no `target_os` gating. On Unix it connects
  to the usbmuxd socket at `/var/run/usbmuxd` by default (overridable with
  `USBMUXD_SOCKET_ADDRESS`), which is exactly where Linux usbmuxd
  (libimobiledevice) listens. Pairing records are read through usbmuxd
  (`ReadPairRecord`), so the record store belongs to the daemon
  (`/var/lib/lockdown` on Linux), not to iph.
- mDNS for RemotePairing endpoint discovery uses the pure-Rust `mdns-sd`
  crate, which works on Linux. Only `iph diagnose` shells out to macOS
  `dns-sd` for Bonjour observation; on Linux that probe fails gracefully and
  the report says Bonjour could not be tested (it does not claim the phone
  did not advertise).
- The developer disk image route is OS-neutral: Xcode's local copy if present
  (macOS paths, simply absent on Linux), otherwise a pinned, SHA-256-checked
  download via system `curl`, personalized by Apple's signing server.

So the real blockers are environmental, not code:

1. **usbmuxd must exist and see the phone.** macOS and Windows (Apple Devices)
   ship Apple's usbmuxd. On Linux you must install libimobiledevice's usbmuxd
   and have the phone attached by USB (or already known to that daemon over
   the network) for discovery and pairing.
2. **First pairing needs USB + Trust.** A pairing record is created when the
   phone trusts the host over USB. A VM without USB passthrough cannot create
   one, and records are host-specific.
3. **Network reachability.** Wi-Fi lockdown and RemotePairing need the phone
   reachable over IP (same LAN, or a VPN such as Tailscale for RemotePairing).
   RemotePairing registration itself must first happen while the phone is on
   USB or the same Wi-Fi (`iph connect --ip`), per upstream design.
4. **State directory was macOS-shaped.** Upstream `state_dir()` returned
   `~/Library/Application Support/iph` on every non-Windows OS.

## Patches in this fork

Only `src/paths.rs` was changed:

- `state_dir()`: macOS keeps `~/Library/Application Support/iph`; Linux/other
  Unix now uses `$XDG_STATE_HOME/iph` (default `~/.local/state/iph`).
- `config_dir()`: on Linux, `$XDG_CONFIG_HOME/iph` is honored before the
  existing `~/.config/iph` default.

No protocol, transport, or device code was modified.

## Build (verified on Ubuntu 24.04, x86_64)

```sh
# Rust toolchain, user-local, no sudo
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y --profile minimal
export PATH="$HOME/.cargo/bin:$PATH"

cargo build --release   # produces target/release/iph
```

Verified 2026-12-14 in a Linux VM (4 vCPU, ~8 GB RAM, `CARGO_BUILD_JOBS=1`,
`CARGO_PROFILE_RELEASE_OPT_LEVEL=2`): clean release build of v0.1.16 in about
13 minutes, no compile errors, no patches beyond `src/paths.rs`.
`iph --version` prints `iph 0.1.16`; `iph --help` and `iph scripts` work;
state files land in `~/.local/state/iph` as intended.

With no usbmuxd and no phone reachable, device commands fail gracefully with
JSON, e.g. `iph doctor` and `iph devices` return exit code 1 and:

```json
{"ok":false,"outcome":"not_sent","error":{"code":"usbmuxd_unreachable","message":"usbmuxd.ListDevices: usbmuxd.connect\n\nCaused by:\n    0: device socket io failed\n    1: No such file or directory (os error 2)"}}
```

## What is NOT verified

- **No real iPhone has been driven from Linux yet.** Discovery, pairing,
  tunnel, accessibility reads, input, screenshots, and DDI mounting over a
  Linux usbmuxd are untested. The protocol code is unchanged from upstream,
  which is verified on macOS/Windows, but that is inference, not proof.
- Whether libimobiledevice's usbmuxd fully satisfies iph's expectations
  (ListDevices shape, `ReadPairRecord`, network device entries) is untested.
- `iph diagnose` Bonjour observation needs `dns-sd` (macOS) and is skipped
  with an explicit note on Linux; an `avahi-browse` equivalent is future work.

## Reaching a phone from a Linux VM

In increasing order of practicality for a cloud VM with no USB:

1. **Linux desktop/laptop with USB**: install `usbmuxd` + `libimobiledevice`
   tools from your distro, plug in the phone, tap Trust, enable Developer
   Mode, then `iph setup` / `iph doctor`. This is the only route that can
   create a first pairing record on Linux.
2. **Same LAN**: if the VM/host and phone share a LAN and the phone already
   trusts this host identity, Wi-Fi lockdown via `iph connect --ip <phone-ip>`
   may work. A cloud VM is not on the phone's LAN, so this does not apply
   there.
3. **Tailscale / VPN + RemotePairing**: upstream supports registering a VPN
   address, but registration must happen while the phone is also on USB or
   the same Wi-Fi as the host running iph, and the RemotePairing record is
   created from an existing paired route. A cloud VM therefore cannot
   bootstrap this alone; a Mac/Windows/Linux host next to the phone must do
   the first registration, and whether the resulting records can be moved to
   the VM is unverified and not recommended without upstream guidance.

## Attribution

Original project: HyunSeob/iphone-cli, MIT License (see `LICENSE`, plus
`LICENSE.idevice` and `LICENSE.jktcp` for vendored components). This fork
keeps all license files and upstream history. Please consider sending the
`src/paths.rs` change upstream as a pull request instead of maintaining a
long-lived fork.
