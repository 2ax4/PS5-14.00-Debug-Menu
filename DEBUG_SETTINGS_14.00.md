# Debug Settings on PS5 14.00

**Verified on retail PS5 firmware 14.00 — 2026-12-18.**

`payload.probe714.js` unlocks **Debug Settings** on the PS5 14.00 build by combining
the Galberik WebKit userland chain with a stale-GPU-PTE kernel read/write path and a
page-table remap of the kernel debug-flag page.

![Debug Settings menu open on PS5 14.00](assets/debug-settings-14.00.png)

> **Status / scope.** This is a major milestone toward a full jailbreak, but it is
> **not a permanent jailbreak or Linux yet**. The remapped page belongs to the
> User's Guide / WebContent process, so the menu stays available while that process
> and the console stay alive. Reboot or killing the Guide process loses the change
> until the exploit is run again. No firmware files or console-specific secrets are
> required: the only hardcoded inputs are the 14.00 offsets and the KASLR slide is
> leaked at runtime.

## What was observed

- The console stayed alive after the run (`VERDICT 81`, cleanup completed).
- Settings shows **`★Debug Settings`** at the bottom of the Settings list, and the
  menu opens (screenshot above).
- Kernel flag reads after the remap match the intended values exactly:

| Field (offset from page base) | Before | After |
|---|---:|---:|
| flags @ `S` (`0x64`) | `0x0100000000000003` | `0x0100000000000017` |
| target @ `0x6c` | `0x0000000422009002` | `0x0000000422008202` |
| QA flags @ `0x88` | `0x0000000000000000` | `0x0000000000010300` |
| token @ `0xec` | `0x0000000000000000` | `0x0000000100000000` |

- Full host output for the successful run:
  [`evidence/14.00-debug-settings-host.log`](evidence/14.00-debug-settings-host.log).
  Key beacons:

```text
P714H ... rootOk=1
P714L ... slide=0x5bda0000 ... preSf=0x0100000000000003 ...
P714CP ... copyLeaf=0x800000002ef3cc67|copyPhys=0x000000002ef3c000|copyOk=1
P714RA ... newPteTest=0x800000089da34125 ... copyOk=1
P714RB ... pteSAddr=0xffffdb429fe321a0|newPteS=0x800000002ef3c121 ... match=1
P714K ... readMatch=1 ... rootFinal=1|verifyOk=1
P714$ ... verifyOk=1|rootFinal=1|testOk=1|copyOk=1|phase=cleanup|err=0
POC_DONE round=71|rounds=72
VERDICT 81
```

## How to run it

### 1. Host side

```sh
git clone https://github.com/MotoSquid/PS5-14.00-Debug-Menu.git
cd galberik-userland
sudo python3 host.py --ip <HOST_LAN_IP>
```

`sudo` is needed on Linux/macOS to bind ports 53 and 443. `host.py` serves the
User's Guide page over HTTPS and prints beacons to its console. The page is
already configured for this run:

```js
window.POC_SCRIPT = 'payload.probe714.js';
```

This is set in `document/en/ps5/index.html`. To go back to the basic notification
demo, set it to `payload.js`.

### 2. Console side (PS5 14.00)

1. Put the PS5 and host on the same LAN.
2. Set the console DNS to the host:
   **Settings → Network → Set Up Internet Connection → Advanced Settings →
   DNS Settings** — primary = host IP, secondary = `0.0.0.0`.
3. Open the User's Guide:
   **Settings → Guide & Tips, Health & Safety, and Other Information →
   User's Guide** (the category may be named `Guide and Tips` on some builds).
   Accept the self-signed certificate once if prompted.
4. Wait for the chain to finish in the host terminal. A successful run ends with
   `P714K ... verifyOk=1`, `P714$ ... copyOk=1`, and `VERDICT <pid>`.
   (The PID and KASLR slide vary per boot; the 14.00 static offsets and flag
   changes stay the same.)
5. Short-press the **PS button** to open the **Control Center**, select **Home**,
   then open **Settings → scroll to the bottom → ★Debug Settings** (see note
   below).

### Keeping the User's Guide alive while checking Settings

We did **not** close the User's Guide app. After `VERDICT`, we short-pressed the
**PS button** to open the **Control Center**, selected **Home**, then opened
**Settings** from the Home screen. Going to Home leaves the User's Guide app
suspended in the background instead of closing it, so its WebContent process
stays alive and the copy page backing `S` stays allocated. Settings is a system
UI that then sees the remapped debug flags.

Do **not** use **Options → Close App** on the User's Guide, reboot, or launch a
memory-heavy game while you want the menu to remain available.

Keep the console running and avoid rebooting or forcing the Guide process closed
while you want the menu to remain available.

### Expect a few attempts (fd-table tail miss)

The exploit needs the retired fd-table tail page to land on one of the freed
stale-GPU-PTE victim pages. That reclaim is probabilistic, so a run can end
cleanly without the exploit primed (`no-tail-or-tb`, `ready=0`, or
`P714L fail=cond`) and Debug Settings will not appear.

On a miss:

1. Close the User's Guide app completely, then reopen it from Settings. A fresh
   WebContent process is required; an in-page `location.reload()` is known to
   reuse the stale heap and keep missing.
2. Wait for the probe to finish again (`VERDICT <pid>` / `P714$ ...`).
3. If several fresh-process tries still miss, power-cycle the console between
   serious runs, then run the probe again from a fresh boot.

When a run succeeds, keep the console and the suspended User's Guide process
alive as described above.

## How it works

### 1. Entry and userland chain

The User's Guide loads the local HTTPS page via a fake
`manuals.playstation.net` DNS record. The page exploits the `CSSFontFace`
lifetime use-after-free (WebKit bug 312202) to get an arbitrary userland read,
builds a CFI-valid native callback, and runs a returning ROP chain that performs
arbitrary syscalls from the sandboxed WebContent process (uid 1).

### 2. Stale-GPU-PTE kernel read/write

The probe allocates shm pages and maps them with `PROT_GPU_R`. It forces a
copy-on-write split with `mprotect(R|W|GPU_R)`, then adds `PROT_GPU_W` so the
still-existing GPU PTEs become writable, and frees/truncates the backing shm.
The freed physical pages are reclaimed by WebContent kernel allocations while
the GPU PTEs still point at them.

The probe grows the fd table to 8220 descriptors with `dup()`, reclaims the
retired fd-table pages, leaks a kernel direct-map pointer and the kernel KASLR
slide, and uses GPU DMA to place forged `struct file` objects in a reclaimed
page. Swapping fd table entries gives controlled kernel `read`/`write` via
`ioctl` and `fchown`/`fchmod` on shm file operations. From there it:

- locates the active `ucred` and patches uid/euid/gid/egid to 0 plus capability
  bit 62 (`P714H rootOk=1`);
- walks the current process `proc → vmspace → pmap → pml4` using the forged-fd
  kernel reads to find the page-table entry for the kernel debug-flag page.

### 3. Why `security_flags` needs a PTE remap

The target is the kernel page at

```text
S = 0xffffffff81c94064 + slide
```

On the successful boot (`slide = 0x5bda0000`):

- `S` PTE: `0x800000089da34121` at direct-map address `0xffffdb429fe321a0`
  (physical page `0x89da34000`).
- The direct-map alias `0xffffdb429da34064` reads the old flags correctly, but
  the physical page belongs to the kernel `LOAD2` image and is write-protected
  at the hypervisor / NPT level. Direct writes through the alias crash the
  console (probe713).

`probe714` therefore writes the page through a user-owned copy page:

1. Reserve user copy page `P714_COPY = 0x601704000`; its PTE is
   `0x800000002ef3cc67` (physical `0x2ef3c000`).
2. Temporarily point the copy page's PTE at `S`'s physical page with the user
   bit set: `newPteTest = 0x800000089da34125`. `mprotect` flushes the TLB and
   the probe copies `S`'s 4 KiB page into user memory, then restores the copy
   page PTE.
3. Edit the copied page at offsets `0x64`, `0x6c`, `0x88`, `0xec` (the four
   fields in the table above) and write it back into the copy page.
4. Point `S`'s PTE at the copy page's physical frame with the original `S` flags:
   `newPteS = 0x800000002ef3c121`. A 32 MiB `/dev/zero` read thrashes the TLB,
   and static kernel reads through the forged fds confirm the new values match
   exactly (`P714RB match=1`, `P714K readMatch=1`).
5. Restore the fd-table page, verify root and console health, and close the
   forged descriptors (`cleanup=8234`).

Because `S`'s PTE now points at the probe's copy page, keeping the User's Guide
/ WebContent process and console alive keeps the Debug Settings change in
place.

## Files changed for this milestone

| Path | Purpose |
|---|---|
| `document/en/ps5/src/poc/payload.probe714.js` | PTE-remap debug-flag unlock |
| `document/en/ps5/index.html` | selects `payload.probe714.js` |
| `document/en/ps5/src/webkit/arw.js` | 14.00 calibration/stability updates for long runs |
| `document/en/ps5/src/native/boot.js`, `call.js`, `rop.js` | stage/ROP support for large probe plans |
| `document/en/ps5/src/firmware/offsets/14.00.js` | extra 14.00 gadgets/stubs |
| `document/en/ps5/src/firmware/calibration/14.00.js` | validated 14.00 heap indices |
| `host.py` | temporary DNS config / writable runtime path |
| `evidence/14.00-debug-settings-host.log` | successful host output |
| `assets/debug-settings-14.00.png` | console screenshot |

## Next steps

- Make the change persistent across reboot (store the modified page where the
  hypervisor lets the kernel write it, or patch the underlying NPT/permission
  path without relying on a live WebContent page).
- Explore Debug Settings features (Game, System, Multi User, PlayStation
  services, accelerated test, console feature flags, controller settings).
- Continue toward a full jailbreak / Linux boot.

## Credits

**Huge thanks to [Andrew-dll](https://github.com/Andrew-dll) (`@Andriushkajs`)**,
who originally posted the
[galberik-userland](https://github.com/Andrew-dll/galberik-userland) userland
exploit that makes this chain possible.

**Huge respect and thanks to [mja00](https://gist.github.com/mja00/f9c4c2d551e1d85cdaff38d8aad3a76e)**
for the public PS5 14.00 stale-GPU-PTE / PF_ROUTE KASLR writeup
([gist](https://gist.github.com/mja00/f9c4c2d551e1d85cdaff38d8aad3a76e)); it
gave us the kernel read path that this extension builds on.

Thanks also to [timytookatimber](https://github.com/timytookatimber) (14.00
offsets/testing) and [5a796d](https://github.com/5a796d) (14.10 offsets/testing)
for their upstream Galberik commits.

This repository's 14.00 kernel read/write path, PTE-remap debug unlock, probe
harness, and write-up are by [MotoSquid](https://github.com/MotoSquid).
