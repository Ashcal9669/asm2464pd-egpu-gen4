# ASM2464PD eGPU on Linux: Gen3 and Gen4 x4 link behaviour

## Summary

- My GPU is an AMD Navi 23: PCI ID 1002:73ff, revision c7, subsystem XFX 1eae:6505. amdgpu reports 28 active compute units and Geekbench reports the board as "AMD Radeon RX 6600". `lspci` lists the ID as "RX 6600/6600 XT/6600M".
- The link behind my ASM2464PD enclosure now trains at 16 GT/s x4 on both the enclosure's downstream port (`0a:00.0`) and the GPU's upstream port (`0b:00.0`). This followed me resoldering every wire on my riser. It had come loose many times and the wiring was already wavy.
- Before that, all three of my attempts to train at 16 GT/s in one boot failed. Each was followed by BadTLP errors and amdgpu reporting "device lost from bus".
- With the port capped at 8 GT/s, the link held x4 for a 5 h 20 min boot with no disconnect, lost device, SMU error, ring timeout or GPU reset, but it logged 7 correctable BadDLLP events on `0b:00.0`.
- Since the resolder I have three boots in the kernel journal, 3 h 6 min in total as of 2026-12-19 02:31. They have no matching error lines, and no `PCIe Bus Error` lines after the first minute of any boot. They include two Geekbench runs and 42 minutes of both my GPUs running hashcat together.
- What I have shown: after the resolder, the link behind the ASM2464PD ran at 16 GT/s x4 under that load without errors. The R43SR is sold as a Gen3 x4 riser, so this is what my unit does after the fix, not a change to its rating.
- What I have not shown: why it started working. Resoldering all the wires is the likely cause, but taking the riser apart to do it could also have changed something else, such as pressure on a connector.

## My hardware and software

- Host: GMKtec NucBox K16, Ryzen 7 7735HS (Rembrandt USB4), Debian 13.
- Kernel: 7.4.0-rc7 with local changes. The relevant patch is in `patches/`. My tree also has changes for another GPU (amdgpu) and for mac80211, which I did not include.
- Boot parameters: `pci=realloc,hpmmiosize=256M,hpmmioprefsize=32G`.
- Enclosure: ASM2464PD. I updated its firmware around 2026-12-13 from a folder holding `AS_USB4_250717_85_00_00.bin` and `AS_USB4_231005_85_00_00.bin`. I have not read back which image is installed.
- Riser: ADT-Link R43SR, M.2 to x16, a Gen3 x4 riser, on its own 12 V / 5 A supply.
- A second GPU, an RX 7600 XT, sits directly on my host and I use it for comparison.

## What I observed

1. **16 GT/s attempts before the fix** (boot of 2026-12-18 01:12). I set the downstream port's target speed to 16 GT/s and retrained with `setpci` at 92 s, 134 s and 377 s after boot. The first BadTLP appeared 0.06 s after I wrote the target speed, and the first "device lost from bus" 1.7 s after that. Once the port read 16 GT/s x4 while `0b:00.0` did not answer, then 2.5 GT/s x1. Evidence: `evidence/gen4-attempts-before-fix.txt`.
2. **8 GT/s cap** (boot of 2026-12-18 01:32, set by my udev rule, with no manual `setpci` in the journal). The link read 8 GT/s x4 on both ends. Ollama was split across both GPUs and `hashcat -m 22000` ran on the GPU behind the ASM2464PD at 90-99% busy and about 97-100 W. The journal shows I started hashcat at 02:10 and again at 02:18, and I saw it running at about 02:17 and 02:22. I did not check whether it ran for the rest of the boot. The boot lasted 5 h 20 min. Matching events: 7 BadDLLP on `0b:00.0` between 03:12 and 05:14, no others. Evidence: `evidence/gen3-boot-errors.txt`, `evidence/load-samples.txt`, `evidence/link-state-8GT-cap.txt`.
3. **After the resolder** (between 18:02 and 18:43 on 2026-12-18). The link reads 16 GT/s x4 on `0a:00.0` and `0b:00.0` (`evidence/link-state-gen4.txt`). The boot of 18:43 (about 1 h, with me setting 16 GT/s by hand at 311 s) and the boot of 19:45 (4 min, link state not recorded) have no matching lines. The boot of 2026-12-19 00:29 had no `sudo setpci` writes in its journal and read 16 GT/s x4, so my udev rule did it, assuming I ran nothing from a root shell. Evidence: `evidence/error-counts-by-boot.txt`.
4. **Both GPUs under load at once.** I ran `hashcat -m 22000 ... -d 4,6` on both for 42 minutes: device #04 (RX 7600 XT) at 100% utilization, 504-505 kH/s, 54-55 C; device #06 (RX 6600, behind the ASM2464PD) at 97-99%, 405-407 kH/s, 56-57 C. For that whole window the journal has 0 matching error lines and 0 PCIe Bus Error lines. `lspci` read right after the run showed 16 GT/s x4 on `0a:00.0` and `0b:00.0`. I did not poll `lspci` during the run. Evidence: `evidence/dual-gpu-hashcat-stress.txt`.
5. **Two Geekbench runs** (RX 7600 XT 86429, the GPU behind the ASM2464PD 69384; `evidence/geekbench.md`). While the two GPUs ran Geekbench at once, 8 samples 5 seconds apart showed 16.0 GT/s x4 on both ends every time. Both GPUs were busy in the same sample in 2 of the 8, and one was idle in the rest (`evidence/load-samples.txt`).
6. **Errors at enumeration.** About 17-18 s into a boot, the kernel logs one correctable and one non-fatal uncorrectable "PCIe Bus Error" on `09:00.0` and on `0a:00.0`. I saw this on the 01:32, 18:43 and 00:29 boots. They are not in the counts above.

`00:03.1` (the host root port) and `09:00.0` (the ASM2464PD upstream port) report 2.5 GT/s x1 in every capture here. I believe those are virtual tunnel links, not the physical link.

## My Linux setup

`udev/99-asm2464pd-egpu.rules` sets the target link speed on the ASM2464PD downstream port and retrains it. The version here sets 16 GT/s (`=4:f`); `=3:f` caps it at 8 GT/s. It matches the ASM2464PD bridge with a maximum link width of x4, which is meant to exclude the upstream bridge (`09:00.0`, x1). Reload with `sudo udevadm control --reload-rules`.

I also run these, and I have not tested whether I need them:

- The boot parameters above.
- `patches/pci-quirks-asm2464pd-keep-gen1-link.diff`: in `pcie_failed_link_retrain()`, for `1b21:2463`, if the port was dropped to 2.5 GT/s and the link is active, keep it there instead of retraining back to full speed. GPL-2.0, as the kernel.

## Enclosure configuration notes

- Static analysis of MPTool v1.0.5.4 shows its Force PCIe Lane selector is configuration byte `0x7B`, bits 5:4: x1 = 0, x2 = 1, x4 = 2, Auto = 3. My original byte was `0xFF`.
- The checksum is byte `0x7F` = `sum(config[0x04:0x7F]) & 0xFF`. A forced-x4 record (`0x7B = 0xEF`, `0x7F = 0x8E`) matches that and read back identical to what I wrote. The original I restored read back identical to the original. After I attached the enclosure with the forced-x4 record it came up as USB 3.2 instead of USB4. I do not know why.

## What I have not established

- The cause of the 16 GT/s failures. This is one riser, one enclosure and one GPU.
- Whether 16 GT/s holds under sustained load longer than the 42-minute dual-GPU run, or under workloads other than hashcat and Geekbench.
- Whether the boot parameters or the patch are needed.
- Anything on Windows, other enclosures, other risers or other GPUs.
