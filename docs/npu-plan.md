# Using the Odin 3's NPU: notes and plan

Status: research only (2026-12-25). Nothing here is built yet.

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

## The blocker to check first: does Armada expose the NPU at all?

Android gives apps the NPU through `/dev/fastrpc-cdsp` and the vendor's `libcdsprpc.so`.
Armada is a different kernel. If its kernel does not boot the CDSP (the DSP the NPU belongs
to) and provide the FastRPC device, phase 2 is impossible, whatever we build. On the handheld:

```bash
ls -l /dev/fastrpc-* /dev/dma_heap/ 2>&1; for r in /sys/class/remoteproc/remoteproc*; do echo "$r $(cat $r/name) $(cat $r/state)"; done; uname -r
```

Wanted: a `fastrpc-cdsp` device, and a remoteproc named like `cdsp` in state `running`.

## Open questions

- **Weights:** FSR 4's network weights are AMD's. DroidDeck packs them from AMD's own files on
  the device. We should do the same and never ship them.
- **Licences:** DroidDeck and NeuralScale are GPL-3.0, compatible with OptiScaler. The QAIRT
  runtime is Qualcomm's: downloaded by the user, not redistributed by us.
- **Cost:** 38 fps in the HZD benchmark on the NPU is promising, but the comparison that
  matters is against SGSR 2 and FSR 3.1 on the GPU in the same game on the Odin 3.
- **HelixSR** (DLSS/FSR 4 networks as D3D12 compute) is the GPU-side alternative; the NPU
  path leaves the GPU free for the game, which is the reason to prefer it on a handheld.
