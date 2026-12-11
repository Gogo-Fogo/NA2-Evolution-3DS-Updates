# NA2 Evolution on New Nintendo 3DS

The PS2 code is statically recompiled for ARM11. A software GS renderer draws the Free Battle prototype while the PICA200 backend is being investigated. The target build is [NA2 Evolution](https://na2evolution.com/) R27 TESTE17 for Naruto Shippuden: Narutimate Accel 2.

| Free Battle | Game Modes |
| --- | --- |
| ![Two Narutos in Free Battle with a five-hit combo and both fighters' HUDs](screenshots/free-battle.jpg) | ![English R27 Game Modes menu with Free Battle visible](screenshots/game-modes.jpg) |

*Azahar captures in New 3DS mode.*

## Tested

Both Portuguese and English R27 builds reached Free Battle in headless Azahar. In the Portuguese reference run, the timer and both fighters' health matched the PC run at every sampled battle checkpoint. The screenshots are from the English run.

## Next

Complete a round on the ARM11 build and measure it on the XL. The current software renderer is a correctness baseline and is too slow for real-time play.

## Follow development

Use **Watch → All Activity** for project notifications. The port is in development. Public builds are pending.
