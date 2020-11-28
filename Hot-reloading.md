This guide explains how to have Mamar communicate with [Project64](https://www.pj64-emu.com/) to play songs without recompiling the game.

This feature is only supported in the desktop version of Mamar, **not** the [web version](https://bgm.imalex.xyz).

### Process

1. Open Mamar and click _Start emulator server_. You may need to give it permission in your OS.

![](https://media.discordapp.net/attachments/573572853065318410/782253379207299123/unknown.png)

2. Set up the Project64 client script [following the installation steps here](https://github.com/nanaian/mamar/tree/main/client/project64).
3. Open Paper Mario (U) in Project64.
4. In Project64, go to _Debugger_ - _Scripts..._ and double-click **mamar.js**.
5. Back in Mamar, press _Open File..._ and open a BGM file (currently must be less than 23 K). If the file was valid, you should be `Ok(...)` in the viewer:

![](https://media.discordapp.net/attachments/573572853065318410/782254068215185428/unknown.png)

6. In-game, go to somewhere where the music won't change automatically, such as the file select. Then, hit _Send to emulator_ in Mamar.

7. After a few seconds, the emulator should begin playing the song you have open in Mamar.