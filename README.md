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

Use **Watch → All Activity** on GitHub to get updates.

[NA2 Evolution on Gogo’s Ports](https://gogo-fogo.github.io/gogos-ports/?port=naruto) · [tsvetanski.com](https://www.tsvetanski.com/)
