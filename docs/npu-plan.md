# Using the Odin 3's NPU: notes and plan

Status: research only (2026-12-25). Nothing here is built yet. Short version: Armada already
exposes the Odin 3 NPU, and Vela already uses it; try Vela before building anything.

## What DroidDeck does

[Droid-Deck/DroidDeck](https://github.com/Droid-Deck/DroidDeck) (Android, SteamOS-like
launcher) gained an NPU upscaler between 9 and 25 December 2026. The key commits:

| Commit | Date | What |
|---|---|---|
| `6a427557d` (#4021) | 12-10 | In-game upscaler: FSR 4, XeSS and DLSS games upscaled on the GPU or the Hexagon NPU |
| `5fb63c452` (#4256) | 12-14 | NPU on HTP v73/v75/v79/v81; **tested on an AYN Odin 3 Portal (v79), Horizon Zero Dawn NPU benchmark 38 fps** |
| `55df18b9d` (#4334) | 12-17 | Resolve FastRPC for the QNN upscaler inside Wine |
| `a1eb05e3b` (#3674), `4e30d5b3f` (#4414) | 12-09, 12-17 | Lossless Scaling frame generation's motion estimation on the NPU, also with 4 MB VTCM |
| `57b48afb7` (#3896) | 12-09 | Optional bridge to Vela's `fsr4npud` (FSR 4 / CuNNy on HTP) |
| `d8d250040` (#4946) | 12-25 | NPU "prepare" step that dies is not restarted on its own |

All of it is GPL-3.0, ported from
[michaelisomer-cyber/Winlator-NeuralScale](https://github.com/michaelisomer-cyber/Winlator-NeuralScale).

### Architecture

Two halves, connected by a small protocol (`fsr4_seam_proto.h`):

1. **Windows bridge DLLs** (x86-64, MinGW) in `tools/upscale/bridges/`: stand-ins for
   `nvngx.dll`, `amd_fidelityfx_*.dll`, `ffx_fsr2/3_*.dll`, `libxess.dll`, `nvapi64.dll`.
   They do no upscaling. Each frame they write the colour, depth, motion-vector and output
   image handles into a host-visible Vulkan "mailbox" buffer and ring a doorbell
   (`vkCmdUpdateBuffer` on a marker buffer). D3D12 reaches Vulkan through vkd3d-proton's
   interop interface, D3D11 through DXVK's.
2. **A native Vulkan layer** (`VK_LAYER_DROIDDECK_upscale`, `tools/upscale/layer/`) on the
   host side. It spots the mailbox by size and magic, and records the upscaler into the
   game's command buffer. Backends: FSR 4.1 Full and Lite (INT8) on the **NPU through
   Qualcomm QNN**, or on the GPU with DP4a; FSR 3.1 and SGSR 2 on the GPU; XeSS 3.

The NPU path (`fsr4_qnn.c`) loads Qualcomm's QAIRT 2.48 runtime (`libQnnHtp.so`,
`libQnnSystem.so`, the v79 skel), shares frames with the NPU through dma-buf memory, and runs
the network asynchronously, a frame behind the GPU by default.

## How it could fit this project

OptiScaler already does the job of the bridge DLLs: it catches the game's DLSS, FSR and XeSS
calls, with its own menu. The natural design is:

- **OptiScaler side (a new patch):** an upscaler backend, next to SGSR, that writes each
  frame into DroidDeck's mailbox format instead of running a shader. It then shows up in
  OptiScaler's list and works for every game OptiScaler supports.
- **Host side:** DroidDeck's Vulkan layer, built for Armada (glibc) and loaded by Proton as an
  implicit layer, with its environment switch set in the plugin's launch wrapper.

Phases, cheapest first:

1. **FSR 4.1 Lite on the GPU, no NPU.** The layer already builds for glibc
   (`build-glibc.sh`), where the NPU code is stubbed out and the GPU backends remain. That
   gives FSR 4-quality upscaling on the Adreno with no NPU work at all, and proves the
   OptiScaler-to-layer seam.
2. **NPU on Linux.** Port `fsr4_qnn.c` from Android to glibc: drop AHardwareBuffer and the
   Android linker namespace, and use its existing FastRPC `rpcmem` fallback. Qualcomm's
   open-source [fastrpc](https://github.com/qualcomm/fastrpc) library provides
   `libcdsprpc.so` on Linux, and QAIRT ships Linux aarch64 host libraries.
3. **Frame generation** (Lossless Scaling's motion estimation on the NPU), later, if it is wanted.

## Armada already exposes the NPU (checked in its source, 2026-12-25)

[armada-os/armada](https://github.com/armada-os/armada) `022f5c6` (2026-12-06, "ship FastRPC and
cDSP runtime for NPU offload"): Fedora's `fastrpc` 1.0.10 (with the unversioned `libcdsprpc.so`),
the system dma-heap built into the kernel, the `armada` user in the `fastrpc` group for
`/dev/fastrpc-cdsp`, and the unsigned-PD DSP runtime per device. **Odin 3 and Odin 3 Portal
(CDSP.HT.3.1-00847.1) are listed and were tested.** Kernel FastRPC fixes followed on
2026-12-20 and 2026-12-24.

## Vela already does this on Armada

[zrprod9-cmyk/vela](https://github.com/zrprod9-cmyk/vela) (GPL-3.0, Vela 0.33.0 on
2026-12-25) is a Decky plugin for Armada that runs FSR 4 (full and fast), SGSR, a "universal"
upscaler for games without one, and 2x-4x frame generation on the Hexagon NPU. Its device
table lists the **Odin 3 as supported**. It ships:

- its own ARM64EC OptiScaler fork (`fork/base-b`): 81 patches on mainline `6de775c`
  (2026-11-24, 123 commits behind master on 2026-12-25), refreshed by hand;
- an NPU service (`npu/`, a systemd sysext) and Vulkan layers (`npu-layer/`, `provider/`).

So the device-side work in phase 2 above is already done by Vela. What differs from this repo:
Vela tracks mainline by hand, while this repo follows it daily.

## Recommended next steps

1. Try Vela on the Odin 3 as it is, against this repo's build on the same games: speed, image
   quality and boot reliability. Use one or the other per game: both install `OptiScaler.dll`.
2. If Vela's NPU results are worth having but its OptiScaler lags, choose between:
   - **contributing upstream** to Vela: offer this repo's daily sync, conflict alerts and clang-cl
     Linux build, so its fork stays current (least ongoing work for us);
   - **porting Vela's NPU patches into this series**: about 60 of its 81 patches, many tied to its
     own base and build fixes, so a large one-off job and more conflicts every week.
3. Only if neither works out: the DroidDeck-layer route described above.

## Open questions

- **Weights:** FSR 4's network weights are AMD's. DroidDeck packs them from AMD's own files on
  the device. We should do the same and never ship them.
- **Licences:** DroidDeck and NeuralScale are GPL-3.0, compatible with OptiScaler. The QAIRT
  runtime is Qualcomm's: downloaded by the user, not redistributed by us.
- **Cost:** 38 fps in the HZD benchmark on the NPU is promising, but the comparison that
  matters is against SGSR 2 and FSR 3.1 on the GPU in the same game on the Odin 3.
- **HelixSR** (DLSS/FSR 4 networks as D3D12 compute) is the GPU-side alternative; the NPU
  path leaves the GPU free for the game, which is the reason to prefer it on a handheld.
