# NA2 Evolution on New 3DS

I’m porting R27 TESTE17 of [I - B’s NA2 Evolution mod](https://na2evolution.com/) for the PS2 game Naruto Shippuden: Narutimate Accel 2. The recompiled PS2 code boots on ARM11 in Azahar and reaches Free Battle after fighter selection. **No public build yet.**

## Fight-opening check

I ran the same opening on PC and in Azahar using Portuguese R27. The timer and both health bars matched at all five checkpoints I sampled.

## Rendering on the XL

The port draws PS2 graphics through a software GS renderer, which is too slow for real-time play. I’m working on a PICA200 renderer so I can test a full round on the XL.

## Design notes

- **Recompiled, not emulated.** NA2-Recomp translates the PS2’s Emotion Engine code to C ahead of time, and this port compiles that C for the ARM11. The mod’s PC build has 69.5 MB of x64 code, which suggests 60–100 MB of ARM code, so the port needs the New 3DS’s 178 MB memory mode.
- **Why a PICA200 renderer.** The software GS renderer recreates the PS2’s graphics chip on the CPU. About 70% of NA2-Recomp’s cost on PC is that graphics path. Moving it to the 3DS GPU, with skinning in a PICA200 vertex shader and GS blending mapped onto PICA blend modes, is the main route to playable speed.
- **An honest target.** 15–20 FPS is the realistic expectation after the renderer work. 30 FPS depends on battle logic fitting in about 1.2 ARM11 cores, which the XL benchmarks will decide.

## Azahar screenshots

| Naruto vs. Naruto | Game Modes |
| --- | --- |
| ![Free Battle with both health bars and a five-hit combo](screenshots/free-battle.jpg) | ![The English R27 menu with Free Battle visible](screenshots/game-modes.jpg) |

*English R27 build.*

## Tools and credits

Built with [devkitARM](https://devkitpro.org/), [libctru](https://github.com/devkitPro/libctru), [citro3d](https://github.com/devkitPro/citro3d), [picasso](https://github.com/devkitPro/picasso) and [tex3ds](https://github.com/devkitPro/tex3ds), packaged with [makerom](https://github.com/3DSGuy/Project_CTR) and [bannertool](https://github.com/carstene1ns/3ds-bannertool), and tested in [Azahar](https://azahar-emu.org/). I use [Ghidra](https://ghidra-sre.org/) for reverse engineering and run [PCSX2](https://pcsx2.net/) alongside Azahar to compare frames. Development uses an AI-assisted pipeline with [Claude Code](https://claude.com/claude-code).

- [NA2 Evolution](https://na2evolution.com/) by I - B: the mod this port runs, R27.
- [ps2-web-recomp](https://github.com/snuri00/ps2-web-recomp) by snuri00: the PS2 static recompiler that NA2-Recomp, the mod’s PC build, is built on.
- [Naruto_recomp](https://github.com/bosco270/Naruto_recomp) by bosco270: an earlier recompilation of the PAL game.

Use **Watch → All Activity** on GitHub to get updates.

[NA2 Evolution on Gogo’s Ports](https://gogo-fogo.github.io/gogos-ports/?port=naruto) · [tsvetanski.com](https://www.tsvetanski.com/)
