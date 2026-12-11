# NA2 Evolution on New 3DS

I’m porting R27 TESTE17 of [I - B’s NA2 Evolution mod](https://na2evolution.com/) for the PS2 game Naruto Shippuden: Narutimate Accel 2. The recompiled PS2 code boots on ARM11 in Azahar and reaches Free Battle after fighter selection. **No public build yet.**

## Fight-opening check

I ran the same opening on PC and in Azahar using Portuguese R27. The timer and both health bars matched at all five checkpoints I sampled.

## Rendering on the XL

The port draws PS2 graphics through a software GS renderer, which is too slow for real-time play. I’m working on a PICA200 renderer so I can test a full round on the XL.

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
