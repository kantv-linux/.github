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

shell --> kan_desktop_shell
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

kan_desktop_shell[<a href="https://github.com/kan-linux/kan-desktop-shell"         style="text-decoration:none;">kan-desktop-shell</a>    </span>];

noctalia[<a href="https://github.com/kan-linux/noctalia"         style="text-decoration:none;">noctalia</a>    </span>];

strata[<a href="https://github.com/kan-linux/strata"         style="text-decoration:none;">strata</a> <br><span style="font-size:10px;"> File Manager </span>];



quickshell[<a href="https://github.com/kan-linux/quickshell"         style="text-decoration:none;">quickshell</a>     <br><span style="font-size:10px;"> QuickShell Git mirror</span>];

```


## Quick Start

https://github.com/kan-linux/kan/discussions/54

## The Kan-Linux way

- Simple is beautiful

   we believe the philosophy of "<b>simple is beautiful</b>" which <b>comes from the great Unix</b>.

- Make it run, then make it right, then make it fast

- Explore and have fun!
  
  we believe the philosophy of <b>try crazy ideas, build wild demos, and push the edge of what’s possible</b>(which is one of the core spirits of ggml-way).

