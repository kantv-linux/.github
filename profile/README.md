## Overview

The main goal of Kan-Linux is to build a concise, secure and Agent-first Linux distro at the edge --- locally and in the cloud. The goal of security is not to build an unbreakable Linux distro, but to minimize TCB/attack surface and maximize SBOM/supply-chain security. 

The kan-linux organization on Github develops and supports the kan-linux and related projects.

```mermaid

graph TD;
LiveISO --> kan
LiveISO --> installer

kan --> build
kan --> toolchain
kan --> system
kan --> vendor
kan --> kernel
kan --> frameworks
kan --> external

frameworks --> mesa
frameworks --> ffmpeg
frameworks --> llama.cpp
frameworks --> gtk4
frameworks --> qt6

mesa --> wayland

wayland   --> Hyprland
wayland   --> quickshell

ffmpeg  --> ffmpeg_src
ffmpeg  --> ffmpeg_deps


llama.cpp --> agents

external --> shell
external --> apps

shell --> omarchy_desktop_shell
shell --> noctalia


apps --> strata
apps --> firefox
apps --> wireshark
apps --> gimp

LiveISO[<span style="font-size:20px;">LiveISO</span>];
kan[<a href="https://github.com/kan-linux/kan"         style="text-decoration:none;">kan</a>     <br><span style="font-size:10px;">Monorepo of Kan-Linux</span>];

installer[<a href="https://github.com/kan-linux/installer"         style="text-decoration:none;">installer</a>     <br><span style="font-size:10px;">Installer of KanLinux</span>];

kernel[<a href="https://github.com/kan-linux/kernel"         style="text-decoration:none;">kernel</a> ];


llama.cpp[<a href="https://github.com/kan-linux/ggml-hexagon/discussions/84"         style="text-decoration:none;">llama.cpp</a>     <br><span style="font-size:10px;"> customized llama.cpp for Kan-Linux</span>];


Hyprland[<a href="https://github.com/kan-linux/Hyprland"         style="text-decoration:none;">Hyprland</a>    </span>];

omarchy_desktop_shell[<a href="https://github.com/kan-linux/omarchy"         style="text-decoration:none;">Omarchy-desktop-shell</a>    </span>];

noctalia[<a href="https://github.com/kan-linux/noctalia"         style="text-decoration:none;">noctalia</a>    </span>];

strata[<a href="https://github.com/kan-linux/strata"         style="text-decoration:none;">strata</a> <br><span style="font-size:10px;"> File Manager </span>];



quickshell[<a href="https://github.com/kan-linux/quickshell"         style="text-decoration:none;">quickshell</a>     <br><span style="font-size:10px;"> QuickShell Git mirror</span>];

```


### News
- `[2026 Dec 02]` migrated to this GitHub organization (full transition complete after GitHub’s rename cooldown period, approximately 90 days, when we switch kantv-linux back to kan-linux)
- `[2026 Nov 28]` [Kan-Linux v0.3.4 released](https://github.com/kan-linux/kan/releases/tag/v0.3.4) (weekly version)
- `[2026 Nov 21]` [Kan-Linux v0.3.3 released](https://github.com/kan-linux/kan/releases/tag/v0.3.3) (weekly version)
- `[2026 Nov 14]` [Kan-Linux v0.3.2 released](https://github.com/kan-linux/kan/releases/tag/v0.3.2) (milestone version)
- `[2026 Nov 09]`Kan-Linux achieved full self-hosting for the first time at 15:20 (UTC+0800) on Nov 09, 2026 
- `[2026 Nov 07]` [Kan-Linux v0.3.1 released](https://github.com/kan-linux/kan/releases/tag/v0.3.1) (weekly version)
- `[2026 Oct 31]` [Kan-Linux v0.3.0 released](https://github.com/kan-linux/kan/releases/tag/v0.3.0) (weekly version)
- `[2026 Oct 24]` [Kan-Linux v0.2.9 released](https://github.com/kan-linux/kan/releases/tag/v0.2.9) (weekly version)
- `[2026 Oct 18]` archive [kantv](https://github.com/kan-linux/kantv) due to limited development resources
- `[2026 Oct 17]` [Kan-Linux v0.2.8 released](https://github.com/kan-linux/kan/releases/tag/v0.2.8) (weekly version)
- `[2026 Oct 10]` [Kan-Linux v0.2.7 released](https://github.com/kan-linux/kan/releases/tag/v0.2.7) (weekly version)
- `[2026 Oct 01]` [Kan-Linux v0.2.6 released](https://github.com/kan-linux/kan/releases/tag/v0.2.6) (weekly version)
- `[2026 Sep 17]` re-launch dev activitiy of Kan-Linux
- `[2026 Sep 14]` first touch with [Omarchy-Linux/Omarchy desktop shell](https://github.com/omacom/omarchy)
- `[2026 May 31]` back to Github and re-launch dev activity of [ggml-hexagon](https://github.com/kan-linux/ggml-hexagon)
- `[2025 Jul 14]` completely left llama.cpp community
- `[2025 Mar 11]` submit 99% hand-written [PR-12326](https://github.com/ggml-org/llama.cpp/pull/12326) to upstream llama.cpp
- `[2025 Feb 12]` create this Github organization and re-launch dev activity of [kantv](https://github.com/kan-linux/kantv) and [ggml-qnn](https://github.com/zhouwg/ggml-hexagon/discussions/18)(rename to ggml-hexagon since 2025 March 19)
- `[2025 Jan 29]` back to Github and llama.cpp community due to DeepSeek-R1
- `[2024 Jul 18]` completely left Github and llama.cpp community
- `[2024 Mar 29]` [PoC:Add Qualcomm mobile SoC native backend for GGML](https://github.com/kantv-ai/kantv/issues/121)
- `[2024 Mar 05]` [first touch with whisper.cpp](https://github.com/kantv-ai/kantv/issues/64)
- `[2024 Feb 22]` first touch with ggml/llama.cpp


## Quick Start

https://github.com/kan-linux/kan/discussions/54

## The Kan-Linux way

- Simple is beautiful

   we believe the philosophy of "<b>simple is beautiful</b>" which <b>comes from the great Unix</b>.

- Make it run, then make it right, then make it fast

- Explore and have fun!
  
  we believe the philosophy of <b>try crazy ideas, build wild demos, and push the edge of what’s possible</b>(which is one of the core spirits of ggml-way).

