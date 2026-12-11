# NA2 Evolution on New Nintendo 3DS

[NA2 Evolution on Gogo’s Ports](https://gogo-fogo.github.io/gogos-ports/?port=naruto)

The ARM11 build runs the [NA2 Evolution](https://na2evolution.com/) R27 TESTE17 boot sequence, mode and fighter selection, and the opening of a Free Battle. Both Portuguese and English builds reached the fight in Azahar. The Portuguese run matched the PC reference at every sampled checkpoint for the round timer and both fighters’ health.

This port statically recompiles the PS2 code for ARM11. A software GS renderer draws the fight and gives me a reference for the PICA200 renderer work. The target is the NA2 Evolution mod for Naruto Shippuden: Narutimate Accel 2.

| Free Battle | Game Modes |
| --- | --- |
| ![Two Narutos in Free Battle with a five-hit combo and both fighters' HUDs](screenshots/free-battle.jpg) | ![English R27 Game Modes menu with Free Battle visible](screenshots/game-modes.jpg) |

*English R27 screenshots captured in Azahar in New 3DS mode.*

## From the fight opening to a full round

The next milestone is a complete Free Battle round on the XL. The current renderer is too slow for real-time play, so the next performance work is moving the fight rendering to PICA200 and measuring frame pacing on the console.

Use **Watch → All Activity** to get development updates. Public builds are pending.

[Georgi Tsvetanski’s portfolio](https://www.tsvetanski.com/)
