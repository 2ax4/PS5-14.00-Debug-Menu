# PS5 14.00 progress ladder — retail stable to full jailbroken Linux

**Current position: Stage 8 of 11 — real `AniketosHEN.elf` loaded, relocated, and `_start` executed (entry proof; full HEN boot is next).**

Legend: ✅ verified on retail PS5 14.00 · 🟡 partial / proof only · ⬜ remaining

## Visual ladder

```text
RETAIL STABLE 14.00
  │
  ├─ ✅ 1. Retail baseline (no exploit, stock 14.00)
  │
  ├─ ✅ 2. WebKit userland entry (CSSFontFace UAF → ARW + ROP + syscalls)
  │
  ├─ ✅ 3. Kernel read/write (stale GPU PTE + forged fds → root + cap62)
  │
  ├─ ✅ 4. Debug Settings unlocked (GPU-vmid physical write to LOAD2 flags)
  │
  ├─ ✅ 5. Unsigned JIT code execution + compiled C payload (jitshm)
  │
  ├─ ✅ 6. Minimal ELF64 loader (parse header/PT_LOAD → jump to e_entry)
  │
  ├─ ✅ 7. Full ELF64 loading features (PIE, BSS, RELATIVE, JUMP_SLOT/NID,
  │       real libc/libkernel imports, multi-page 64KB/256KB image copy)
  │
  ├─ ✅ 8. Real AniketosHEN.elf + elfldr load + relocate + _start entry
  │        proofs (8.8 MB HEN / 397 KB elfldr; entry returned -14 with kpipe=0)
  │
  ├─ ⬜ 9. Full AniketosHEN / elfldr handoff — valid kpipe/kdata + payload_args,
  │        unpatched _start, bootstrapper → TCP 9021/9020 → elfldr on 14.00
  │
  ├─ ⬜ 10. Full jailbroken homebrew runtime on 14.00 (persistent kernel R/W,
  │         kstuff/daemon/ShellUI Toolbox/homebrew launch)
  │
  └─ ⬜ 11. Linux boot on 14.00 (hypervisor/bootloader path + kernel/drivers)
```

## Status table

| # | Stage | What it unlocks | Status | Evidence / probes | Remaining gap |
|---:|---|---|---|---|---|
| 1 | Retail stable 14.00 | Stock PS5 baseline | ✅ | Firmware 14.00 | None (starting point) |
| 2 | WebKit userland entry | Userland arbitrary read, CFI-valid callback, ROP + arbitrary syscalls from sandboxed WebContent (uid 1) | ✅ | Galberik `CSSFontFace` UAF; `payload.probe722.js`/`probe730.js`; `VERDICT` series | Still uid 1 userland only |
| 3 | Kernel read/write + root | Arbitrary kernel R/W through stale GPU PTE + forged file descriptors; KASLR slide; uid/euid/gid/egid 0 + cap62 | ✅ | `probe690`, `probe722` (`P722H rootOk=1`), `P722$` | Temporary per boot; root is process-local |
| 4 | Debug Settings | Physical write to protected kernel `LOAD2` `security_flags` page via GPU `vmid` 8 KB leaf + GPU DMA | ✅ | `probe714` PTE-remap → `probe722` true physical write; `P722G2 match=1`, `P722$ gpuDirect=1` | Survives Guide exit; resets on reboot |
| 5 | Unsigned JIT code execution + C payload | `jitshm` RX/RW mappings; shellcode, libkernel calls, notification; compiled freestanding C payload | ✅ | `probe723` first exec (`eax=0x41414141`); `probe725`–`probe727`; `probe728` compiled C returns `"HOME"` | Still runs inside WebContent sandbox |
| 6 | Minimal ELF64 loader | Parse ELF64 header + `PT_LOAD`, copy static ELF into `jitshm`, call `rx + (e_entry - p_vaddr)` | ✅ | `probe730`: 346-byte static ELF64, `e_entry=0x90`, `elfOk=1`, `CODEEXEC=1`, `VERDICT 134` | Single static RX `PT_LOAD` only |
| 7 | Full ELF64 loading features | Multi-segment PIE, BSS zeroing, `RELATIVE` relocations, `JUMP_SLOT`/NID imports, real libc/libkernel calls (`malloc`, `memset`, `memcpy`, `strlen`, `free`, `getpid`, notification), multi-page/64 KB/256 KB images via XHR/chunked copy | ✅ | `probe731` PIE+RELATIVE; `probe732` JMP_SLOT; `probe733` 0x3000 image; `probe734` 64 KB/4 chunks; `probe736` real imports; `probe737` 256 KB/16 chunks; `probe738` XHR fetch | Still a self-contained loader proof; no full runtime/process setup yet |
| 8 | Real AniketosHEN / `elfldr` ELF load + `_start` entry proof | Fetch real 8,813,968-byte `AniketosHEN.elf` (3 `PT_LOAD`, 439 `RELATIVE` + 81 symbol relocations, 78/78 NIDs) and real 397,024-byte `elfldr-1360.elf` (3 `PT_LOAD`, 140 `RELATIVE` + 24 imports); map into RWX `jitshm` and execute `_start` | ✅ entry proof / 🟡 full boot | `probe739` load+relocate; `probe740`–`probe744` crash diagnosis; `probe745` AniketosHEN entry (`loads=3`, `rela=439`, `sym=81`, `resCnt=78`, `entryOk=1`, `CODEEXEC=1`, `VERDICT 84`); `probe747` real `elfldr` entry (`loads=3`, `rela=140`, `sym=24`, `entryOk=1`, `CODEEXEC=1`, `VERDICT 102`) | `kpipe_addr`/`kdata_base_addr` were zero → both took `-14` path and needed diagnostic epilogue patches to return cleanly. Not the full HEN stack yet. |
| 9 | Full AniketosHEN / elfldr handoff | Valid kernel pipe/kdata `payload_args`, unpatched `_start`, bootstrapper → TCP 9021/9020 → `elfldr`/onion loader on 14.00 | ⬜ next | Reference: `AniketosHEN` upstream (currently 13.60 max) + `elfldr` | Need real kpipe/kdata kernel R/W context and 14.00 offsets for upstream stack |
| 10 | Full jailbroken homebrew runtime | Persistent kernel R/W, reboot-persistent hooks, `kstuff`/`ShadowMountPlus`/daemon/ShellUI Toolbox, homebrew loading | ⬜ | Future work | Reboot persistence + 14.00 ports/offsets; package/homebrew setup |
| 11 | Linux boot on 14.00 | Custom bootloader/hypervisor path + Linux kernel + initramfs + drivers on retail 14.00 | ⬜ final goal | Future work | Hypervisor/boot path not solved on 14.xx; requires kernel + low-level boot chain |

## Mermaid view

```mermaid
flowchart TB
    S1["1 · Retail stable 14.00"]:::done
    S2["2 · WebKit userland entry<br/>UAF → ARW → ROP/syscalls"]:::done
    S3["3 · Kernel R/W + root<br/>stale GPU PTE + cap62"]:::done
    S4["4 · Debug Settings<br/>GPU-vmid physical write"]:::done
    S5["5 · JIT code exec + C payload<br/>jitshm RX/RW"]:::done
    S6["6 · Minimal ELF64 loader<br/>probe730"]:::done
    S7["7 · Full ELF64 features<br/>PIE · RELATIVE · JUMP_SLOT/NID · 256 KB"]:::done
    S8["8 · Real AniketosHEN + elfldr load + _start<br/>probe745/747 · entry proof (-14 path)"]:::partial
    S9["9 · Full AniketosHEN / elfldr handoff<br/>valid kpipe/kdata · 14.00 stack"]:::todo
    S10["10 · Full jailbroken homebrew runtime<br/>persistent R/W · kstuff · ShellUI"]:::todo
    S11["11 · Linux boot on 14.00<br/>HV/bootloader + kernel + drivers"]:::todo

    S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7 --> S8 --> S9 --> S10 --> S11

    classDef done fill:#1f883d,stroke:#1f883d,color:#ffffff;
    classDef partial fill:#d29922,stroke:#d29922,color:#ffffff;
    classDef todo fill:#6e7781,stroke:#6e7781,color:#ffffff;
```

## Caveats

- **Not a full jailbreak or Linux yet.** Stage 8 is an entry-execution proof:
  AniketosHEN ran with zero `kpipe`/`kdata`, returned `-14` (`0xfffffff2`) to
  `payloadout`, and needed the diagnostic epilogue patch to return cleanly.
- The Debug Settings physical write is **temporary per boot** (survives Guide
  exit/close while powered on; resets on reboot).
- The loader supports ELF64 PIE, multiple segments, BSS, RELATIVE and
  JUMP_SLOT/NID imports for self-contained payloads; full runtime/libc process
  setup is still ahead.
- Full Linux on 14.00 still needs the low-level boot/hypervisor path in addition
  to the jailbroken 14.00 process.

## Evidence & links

- [Debug Settings physical write](DEBUG_SETTINGS_14.00.md)
- [JIT code execution + compiled C + ELF64 loader proof](CODE_EXEC_ELF_14.00.md)
- Latest repo: https://github.com/MotoSquid/PS5-14.00-Debug-Menu
