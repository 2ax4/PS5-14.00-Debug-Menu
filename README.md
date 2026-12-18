<p align="center">
  <img src="assets/banner.png" alt="Galberik Userland" width="100%">
</p>

# PS5 Galberik Userland

<p align="center">
  <img src="https://img.shields.io/badge/platform-PS5-003791?style=for-the-badge&logo=playstation&logoColor=white" alt="platform">
  <img src="https://img.shields.io/badge/firmware-13.60%20%7C%2014.00%20%7C%2014.10-2ea44f?style=for-the-badge" alt="firmware">
  <img src="https://img.shields.io/badge/privilege-userland%20(uid%201)-orange?style=for-the-badge" alt="privilege">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green?style=for-the-badge" alt="license"></a>
</p>

WebKit exploit for the PlayStation 5 User's Guide WebView, firmware 13.60
through 14.10, with a PS5 14.00 kernel read/write + Debug Settings unlock
extension.

<p align="center">
  <img src="https://img.shields.io/badge/PS5%2014.00%20Debug%20Settings-UNLOCKED-8957e5?style=for-the-badge" alt="14.00 Debug Settings unlocked">
</p>

> ## Milestone: Debug Settings on PS5 14.00
>
> **2026-12-18:** Debug Settings is open on retail PS5 14.00 using
> `payload.probe722.js`. The probe extends the userland chain with a
> stale-GPU-PTE kernel read/write path and performs a **true physical write to
> the protected kernel `LOAD2` debug-flag page** via GPU DMA: it patches the
> process GPU `vmid` 8 KB leaf for a copy page to point at `S`'s physical frame,
> copies the modified page, and restores the leaf. No CPU PTE remap is needed,
> so the change survives closing/leaving the User's Guide while the console
> stays on (until reboot). The earlier `probe714` PTE-remap path remains as an
> automatic fallback.
>
> **See the full process, evidence, and step-by-step how-to:
> [DEBUG_SETTINGS_14.00.md](DEBUG_SETTINGS_14.00.md).**
>
> This is not a reboot-persistent jailbreak yet: the physical write still resets
> on reboot (the kernel image reloads and KASLR changes). **After `VERDICT`,
> short-press PS → Control Center → Home, then open Settings from Home → ★Debug
> Settings.** After a reboot, run the probe again.
>
> **Expect a few attempts:** the fd-table tail reclaim is probabilistic, though
> `probe722` adds a c2/P2 tail fallback, dual-donor free in round 9, and slot
> flag bits that preserve `FREAD`/`FWRITE`. If the probe reports a tail miss
> (`P722F ready=0`, `leak=none` / `ready=0`) or Debug Settings does not appear,
> close and reopen the User's Guide for a fresh WebContent process and try
> again. Avoid `location.reload()` (it reuses the stale heap); a hard
> power-cycle between stubborn runs is fine.
>
> **Special thanks to [Andrew-dll](https://github.com/Andrew-dll) (`@Andriushkajs`)**,
> who originally posted the
> [galberik-userland](https://github.com/Andrew-dll/galberik-userland) userland
> exploit — this milestone builds directly on his chain. **Huge respect and
> thanks to [mja00](https://gist.github.com/mja00/f9c4c2d551e1d85cdaff38d8aad3a76e)**
> for the public PS5 14.00 stale-GPU-PTE / PF_ROUTE KASLR writeup that gave us
> the kernel read path, and for the stability suggestions that helped land the
> physical write.

<h2 align="center">NOT A FULL JAILBREAK!</h2>

> **Scope.** The base Galberik chain stays in userland (`CSSFontFace` UAF +
> native ROP syscalls inside the sandboxed WebContent uid 1 process). The
> 14.00 Debug Settings extension (`payload.probe722.js`) adds a kernel
> read/write primitive, a temporary GPU-vmid-leaf physical write to kernel debug
> flags, and a probe714 PTE-remap fallback. There is still no ELF loader and no
> persistent root/Linux boot.

## Overview

The chain targets a `CSSFontFace` lifetime use-after-free (WebKit bug 312202),
turns the reclaimed object into an arbitrary userland read, builds a CFI-valid
native callback, and executes a returning ROP chain that performs `getpid` and
`sceKernelSendNotificationRequest`.

The UAF is in the `FontFaceSet::load` path: while the native frame holds
`matchingFaces`, a synchronous `FontFace.loaded` resolution runs author script
that removes the `@font-face` rule. On pre-fix builds the face is released and
reclaimed by a 192-byte `ArrayBuffer`; on fixed builds the `Ref` keeps it alive.

The relevant upstream change is `db05eacaeb0c` (cherry-pick `37857d26`), which
replaces `Vector<std::reference_wrapper<CSSFontFace>>` with
`Vector<Ref<CSSFontFace>>` in `FontFaceSet::load`.

## Firmware support

| Firmware | WebKit build | Offsets | Heap geometry | Status |
|---|---|---|---|---|
| `13.60` | `Neko.1340` (`e63acdc1…`) | verified | device-calibrated | reference profile |
| `14.00` | `Neko.1400` | verified against dumps | device-calibrated | tested on device; Debug Settings unlocked via physical write (survives Guide exit, until reboot) |
| `14.10` | `Neko.1400` | verified against dumps | device-calibrated | tested on device |
| `14.20`+ | — | — | — | patched upstream, not supported |

`14.00` and `14.10` NKWebKit LOAD segments are byte-identical, so the WebKit
offsets are shared.

## Requirements

- A PS5 on one of the vulnerable firmware versions.
- A host on the same LAN with Python 3.
- Network access from the console to the host for DNS and HTTPS.

## Quick start

```sh
git clone https://github.com/MotoSquid/PS5-14.00-Debug-Menu.git
cd PS5-14.00-Debug-Menu
sudo python3 host.py
```

This repository's 14.00 Debug Settings probe is the default POC
(`window.POC_SCRIPT = 'payload.probe722.js'` in `document/en/ps5/index.html`).
For the upstream base notification demo, change it to `payload.js`.
The complete 14.00 walkthrough is in
[DEBUG_SETTINGS_14.00.md](DEBUG_SETTINGS_14.00.md).

`sudo` is required on Linux and macOS to bind `443` and `53`. On Windows run
`py host.py` (or `python host.py`) without elevation, and allow Python through
the firewall once so the console can reach the HTTPS host.

`host.py` detects the host LAN address, writes a temporary DNS config, and starts the
fake DNS server and the HTTPS host. `python3 host.py --help` lists `--port`,
`--dns-port`, `--ip`, and `--no-dns`; `PS5_HOST_PORT`, `PS5_DNS_PORT` and
`PS5_IP` provide the same defaults through the environment.

The address comes from the default route. With a VPN or several adapters the
wrong one can be picked, so pass `--ip` or `PS5_IP` to override it. Use
`--no-dns` when DNS is handled by another host.

On the console:

1. Settings → Network → Set Up Internet Connection → Advanced → DNS:
   primary = host IP, secondary = `0.0.0.0`.
2. Settings → User's Guide, accept the untrusted certificate once.
3. The page runs the chain and reports progress through beacons.

## Chain

```mermaid
flowchart TD
    A["User's Guide JavaScript"] --> B["FontFace.prototype.then re-entrancy"]
    B --> C["style.remove() frees the CSS-backed CSSFontFace"]
    C --> D["192-byte ArrayBuffer reclaim"]
    D --> E["Arbitrary userland read via CSS serialization"]
    E --> F["libSceNKWebKit base from the client address point"]
    F --> G["CFI-valid CSSFontFace client callback"]
    G --> H["Two stack captures and one returning pivot"]
    H --> I["getpid + sceKernelSendNotificationRequest"]
    I --> J["Normal return to JavaScript"]

    classDef entry fill:#003791,stroke:#003791,color:#ffffff;
    classDef exit fill:#1f883d,stroke:#1f883d,color:#ffffff;
    class A entry;
    class J exit;
```

## Checking the result

The page prints progress to the on-screen console and sends one beacon per
step. A successful run ends with:

- `VERDICT <pid>` — the chain completed and `<pid>` is the `getpid()` result;
- a system notification reading `Galberik Userland. @Andriushkajs` (or
  `Squids Userland. @motosquid` when using this fork's `payload.js`);
- `POC ret=…` when the POC plan made additional native calls.

For the 14.00 Debug Settings probe (`payload.probe722.js`), success also shows:

- `P722H ... rootOk=1` — uid/euid/gid/egid 0 and capability 62 obtained;
- `P722V6 ...|newLeaf=...` and `P722VP ...|ret=0` — GPU vmid 8 KB leaf patched
  to `S`'s physical frame;
- `P722G2 ...|match=1` — GPU DMA wrote the real `LOAD2` page and kernel reads
  show the new flags;
- `P722K ... verifyOk=1|rootFinal=1` — verification and cleanup passed;
- `P722$ ... gpuDirect=1|phase=cleanup|err=0` — final probe summary;
- **Settings → ★Debug Settings** visible and openable on the console.

The earlier PTE-remap probe (`payload.probe714.js`) reports `P714RB ... match=1`
and `P714$ ... copyOk=1` instead.

Useful markers when diagnosing a failure:

| Marker | Meaning |
|---|---|
| `VERDICT` | final result or failure code |
| `SETTER_RETURN` | the native callback returned to JavaScript |
| `PIVOT_POST` | the stack pivot completed and the ROP chain ran |
| `POC` | the extra POC call was executed |
| `STAGE_STOP` | the native stage aborted; the message carries the reason |

## POC API

POCs are served scripts under `document/en/ps5/src/poc/`. The harness always
prepends a `getpid` syscall; `poc_run()` returns additional calls. The file is
loaded with a cache-busting query during native stage boot (phase 2), so editing
it and reloading the User's Guide is enough to try a new plan.

```js
function poc_syscall(id, args = []) { ... }
function poc_call(address, args = []) { ... }

function poc_notify(request) {
  return poc_call(native_context.targets.notify_fn, [0, request, 0xc30, 0]);
}

function poc_run() {
  const request = malloc(0xc30);

  write32(request + 0x10, 0xffffffff);
  write32(request + 0x2c, 1);
  write_string(request + 0x2d, 'Galberik Userland. @Andriushkajs');
  write_string(request + 0x42d, 'cxml://psnotification/tex_icon_system');

  return [poc_notify(request)];
}
```

Native calls are synchronous: the JavaScript thread blocks until the ROP chain
returns. Bulk I/O from a POC would need its own thread (`thr_new`) and a
completion channel rather than an `await`.

POC scripts may also define `poc_prepare()` (runs once after stack capture,
before the main chain) and `poc_finish()` (runs after the chain). Post-pivot
`native_call()` is not reliable on this build, so probes keep their syscalls in
the main chain. The one-call template `payload.probe6.js` is the shape to use
for Phase 2: `getpid` plus one syscall. Set `window.POC_SCRIPT` in
`document/en/ps5/index.html` to select a plan; the default is `payload.js`.
`SANDBOX_MAP.md` contains the Phase 1 results and `KERNEL_ROADMAP.md` the path
from the userland chain to kernel access.

## Offsets

### 13.60

`13.60` uses the `Neko.1340` WebKit build (`e63acdc1…`).

| Field | 13.60 |
|---|---:|
| `wk_client_ap` | `0x3249a78` |
| `wk_function_ap` | `0x313e550` |
| `wk_function_slot2` | `0x7e0c00` |
| `wk_fake_client_vtable` | `0x32497f0` |
| `wk_pivot` | `0x2ab6cbe` |
| `wk_capture` | `0x2ab6c9b` |
| `wk_ret` | `0x1750` |
| `wk_pop_rax_ret` | `0x22a12c6` |
| `wk_pop_rdi_ret` | `0x288b2` |
| `wk_pop_rsi_ret` | `0x1ee7a` |
| `wk_pop_rdx_ret` | `0xfa7a2` |
| `wk_pop_rcx_ret` | `0x80597` |
| `wk_pop_r8_ret` | `0x25624d0` |
| `wk_pop_r9_ret` | `0x24535d2` |
| `wk_store_rax_ret` | `0x3881f` |
| `wk_pop_rsp_ret` | `0xa1138` |
| `wk_errno_got` | `0x334e230` |
| `wk_strerror_got` | `0x334e250` |
| `lk_errno` (`__error`) | `0xf7d0` |
| `lk_close` (syscall stub) | `0x1c310` |
| `lk_notify` | `0x48b0` |
| `lc_strerror` | `0x7b730` |

### 14.00 / 14.10

`14.00` and `14.10` share the WebKit-side offsets and the `libkernel` values.

| Field | 14.10 | 14.00 |
|---|---:|---:|
| `wk_client_ap` | `0x324db28` | `0x324db28` |
| `wk_function_ap` | `0x3145ab0` | `0x3145ab0` |
| `wk_function_slot2` | `0x7e0b60` | `0x7e0b60` |
| `wk_fake_client_vtable` | `0x324d8a0` | `0x324d8a0` |
| `wk_pivot` | `0x2ab821e` | `0x2ab821e` |
| `wk_capture` | `0x2ab81fb` | `0x2ab81fb` |
| `wk_ret` | `0x1750` | `0x1750` |
| `wk_pop_rax_ret` | `0x3c71e` | `0x3c71e` |
| `wk_pop_rdi_ret` | `0x288b2` | `0x288b2` |
| `wk_pop_rsi_ret` | `0x1ee7a` | `0x1ee7a` |
| `wk_pop_rdx_ret` | `0x29420c` | `0x29420c` |
| `wk_pop_rcx_ret` | `0x80537` | `0x80537` |
| `wk_pop_r8_ret` | `0x8ce1c` | `0x8ce1c` |
| `wk_pop_r9_ret` | `0x80536` | `0x80536` |
| `wk_store_rax_ret` | `0x385af` | `0x385af` |
| `wk_pop_rsp_ret` | `0xa1488` | `0xa1488` |
| `wk_errno_got` | `0x3352240` | `0x3352240` |
| `wk_strerror_got` | `0x3352260` | `0x3352260` |
| `lk_errno` (`__error`) | `0xf890` | `0xf890` |
| `lk_close` (syscall stub) | `0x1c500` | `0x1c500` |
| `lk_notify` | `0x49a0` | `0x49a0` |

Static checks performed while deriving these values:

- every gadget was checked byte-for-byte (`pop reg; ret`, `mov [rdi], rax; ret`,
  `mov rsp, rdi; ret`, …);
- `wk_function_ap + 0x10` is the relocation addend `0x7e0b60`;
- `wk_client_ap` and `wk_fake_client_vtable` resolve to real relocation-backed
  vtables with `.text` pointers;
- `wk_errno_got` and `wk_strerror_got` are import stubs `push 0xd` / `push 0x11`,
  matching the 13.60 import indices for `__error` and `strerror`;
- `lk_close + 7` is `mov r10, rcx; syscall`;
- `lk_notify` is the `deviceId -> fd -> write` wrapper with `EINTR` retry.

The heap calibration indices are not derivable from the binaries; they are
device- and build-specific and live in `src/firmware/calibration/<version>.js`.

## Logging

Everything goes to the console of the Python process:

| Line | Content |
|---|---|
| `[LOG] beacon <tag> <data>` | one line per beacon |
| `[LOG] <method> <path> <code>` | HTTP request served by `host.py` |
| `>> ...` | fake DNS activity from `scripts/fakedns.py` |

## Troubleshooting

- **Page does not load after the certificate prompt.** Reopen User's Guide; a
  fresh console profile asks again.
- **DNS does not resolve.** Check the fake DNS lines in the server console and
  confirm the temporary DNS config maps `manuals.playstation.net` to the host address.
  The console DNS must point at the host, with `0.0.0.0` as secondary.
- **Port already in use.** `host.py` exits when it cannot bind `443` or `53`.
  Stop the other service, or move the ports with `--port` / `--dns-port` and
  forward them on the router; the console itself always targets `443`/`53`.
- **Unreliable runs.** Reliability depends on the WebContent heap state. Close
  and reopen User's Guide so each attempt runs in a fresh process.

## Repository layout

```text
host.py                          HTTPS host, beacon receiver and launcher
scripts/fakedns.py               fake DNS server
scripts/dumpserver.py            optional TCP dump receiver (5656)
certs/                           local TLS material (certificate + key)
KERNEL_ROADMAP.md                path from the userland chain to kernel R/W
PHASE1_REPORT.md                 Phase 1 sandbox attack-surface report
PHASE2_PLAN.md                   Phase 2 kernel-vulnerability workstreams
README.md                        project overview and quick start
DEBUG_SETTINGS_14.00.md          14.00 Debug Settings process, evidence, how-to
assets/debug-settings-14.00.png  PS5 14.00 Debug Settings console screenshot
evidence/14.00-debug-settings-physical-host.log  successful probe722 physical-write run
evidence/14.00-debug-settings-host.log           earlier probe714 PTE-remap run
SANDBOX_MAP.md                   Phase 1 sandbox probe details and raw results
document/en/ps5/
  index.html                     User's Guide entry page (selects probe722)
  src/core.js                    logger, version, syscall table
  src/main.js                    bootstrap and firmware selection
  src/poc/payload.js             notification POC plan
  src/poc/payload.probe714.js    earlier 14.00 PTE-remap Debug Settings unlock
  src/poc/payload.probe722.js    14.00 GPU-vmid physical-write Debug Settings unlock
  src/webkit/arw.js              FontFace UAF and arbitrary read
  src/native/boot.js             stage locator, CFI graph, pivot
  src/native/rop.js              ROP chain builder
  src/native/call.js             native call helper
  src/native/arena.js            stage arena
  src/poc/payload.js             notification POC plan
  src/poc/payload.probe.js       sandbox probe, batch 1
  src/poc/payload.probe2.js      sandbox probe, batch 2
  src/poc/payload.probe3.js      sandbox probe, batch 3
  src/poc/payload.probe4.js      sandbox probe, batch 4
  src/poc/payload.probe5.js      sandbox probe, batch 5 (umtx SHM)
  src/poc/payload.probe6.js      one-call UMTX_OP_SHM template
  src/poc/payload.probe7.js      errno control probe
  src/poc/payload.probe8.js      libkernel stub diagnostic (XOM-limited)
  src/poc/payload.probe9.js      full _umtx_op wrapper probe (needs dump)
  src/firmware/offsets/          per-firmware RVAs
  src/firmware/calibration/      per-firmware heap geometry
tools/                           probe parser and offline probe test
```

## Limitations

- The 14.00 Debug Settings unlock is temporary per boot: the physical write
  survives closing/leaving the User's Guide while the console stays on, but it
  does not survive reboot.
- No ELF loader and no boot path to Linux yet.
- 13.60 / 14.10 retain the upstream userland-only chain.

## Security and legal

This is research code. No firmware binaries, dumps, console keys, or Sony code
are included in the repository. `dump/` and `config/` are excluded from version
control.

`certs/localhost.pem` is a self-signed development certificate for the fake
HTTPS host and contains its private key; it is committed so a fresh clone can
serve HTTPS immediately. Treat it as a local development credential, not as a
secret, and regenerate it if you deploy the host anywhere else.

Use this only on hardware you own and are authorised to test.

## Credits

**Special thanks to [Andrew-dll](https://github.com/Andrew-dll)
(`@Andriushkajs`) — original author of the
[galberik-userland](https://github.com/Andrew-dll/galberik-userland) exploit.**
This milestone builds directly on his original userland chain.

**Huge respect and thanks to [mja00](https://gist.github.com/mja00/f9c4c2d551e1d85cdaff38d8aad3a76e)**
for the public PS5 14.00 stale-GPU-PTE / PF_ROUTE KASLR writeup
([gist](https://gist.github.com/mja00/f9c4c2d551e1d85cdaff38d8aad3a76e)) that
gave us the kernel read path and for stability suggestions (dual donor free,
c2 tail fallback, unique slot flags, and the one-shot JIT direction).

- [Andrew-dll](https://github.com/Andrew-dll) — original galberik-userland exploit
- [mja00](https://gist.github.com/mja00/f9c4c2d551e1d85cdaff38d8aad3a76e) — public 14.00 stale-GPU-PTE / PF_ROUTE KASLR writeup + stability suggestions
- [timytookatimber](https://github.com/timytookatimber) — upstream 14.00 offset fixes and testing
- [5a796d](https://github.com/5a796d) — upstream 14.10 offsets and testing

For the time spent on research.

## License

MIT. See [LICENSE](LICENSE) for the full text.
