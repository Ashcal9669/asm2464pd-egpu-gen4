Two Geekbench 7.0.0 OpenCL results on the same machine. The Geekbench site returns a challenge page to automated tools (a plain fetch got Cloudflare's "Just a moment" page, then HTTP 403), so I copied these scores by hand from the pages in a browser.

| Device | Page | Score | Compute units | Memory | Upload time shown |
|---|---|---|---|---|---|
| Board name "AMD Radeon RX 6600", `gfx1032`, behind the ASM2464PD | https://browser.geekbench.com/v7/gpu/520980 | 69384 | 14 | 7.98 GB | December 19 2026 12:01 AM |
| "AMD Radeon RX 7600 XT", `gfx1102`, on the host | https://browser.geekbench.com/v7/gpu/520972 | 86429 | 16 | 16.0 GB | December 18 2026 11:59 PM |

The page does not state a time zone. The machine was off at 23:59 and 00:01 local time (EST) and was up from 18:43 to 19:43 EST, so the times are probably UTC. That puts both runs in the 18:43 boot, where the link read 16.0 GT/s x4 on `0a:00.0` and `0b:00.0` at 19:03 EST and the journal has no matching errors for the whole boot. I did not sample the link during those two runs, and I do not know whether they ran at the same time as each other.

Geekbench's "Compute Units" counts workgroup processors, so 14 is 28 CUs. amdgpu also reports 28 active CUs for the GPU behind the ASM2464PD.
