# Dead Dance (SNES) – English translation

Fan patch that translates **Dead Dance** (Jaleco, 1993, Super Famicom) into American English, straight from the Japanese
script. This is not *Tuff E Nuff*, the US version, and its text was not used.

![Title screen](screenshots/01_title.png)

> [!WARNING]
> **Don't load save states made with the Japanese game or with an older patch.** Start the game from power on.

## Features

- The intro, everything the fighters say before, between and after the bouts, and the four endings are in English.
- The eleven red title cards were drawn again in English.
- Menus, options, passwords, high scores and messages are in English.
- **Small English subtitles for the Japanese voices**, drawn by the game itself, when Syoh, Zazi, K's, Sirou and Dolf shout
  their special moves. SELECT turns them on or off in the Option screen.
- **Jaleco's old English intro**, left unused inside the Japanese game, can now be watched: press R in the Option screen.
- **Sound test** on the same page, which the original game does not have: 24 songs, 32 sound effects and the voices.
- **Bugs of the original game fixed:** two ways a fight could go on forever (see below).

| Intro | Title cards |
|---|---|
| ![Intro](screenshots/02_intro.png) | ![The Legend of the Strongest on Earth](screenshots/03_title_card.png) |
| **Dialogue** | **Voice subtitles** |
| ![Dialogue](screenshots/04_dialogue.png) | ![Thunder Fist!](screenshots/05_subtitle.png) |

## EXTRAS page

Press **R** in the Option screen. The original game does not have this page.

| Line | What it does |
|---|---|
| OLD INTRO | Plays an early English intro that Jaleco left unused inside the Japanese game, in their exact words: the year is 2151 and Jado is called JADE. Only the lettering is new |
| MUSIC | The 24 songs of the game |
| SOUND | 32 sound effects |
| VOICE | The fighters' voices, with what they say |

| EXTRAS | Jaleco's old intro |
|---|---|
| ![Extras page](screenshots/06_extras.png) | ![Old intro](screenshots/07_old_intro.png) |

## Bugs of the original, fixed

- If a knockout and TIME UP came at the same instant, the bout never ended and only RESET helped. Now the knockout counts.
- If a bout is over but the game names no winner, it now ends after about ten seconds. This was only seen with life cheats
  turned on.

## Download and patching

Download the zip from [Releases](../../releases) or take the files from the `patches` folder. No game is provided.

1. You need `Dead Dance (Japan).sfc` (No-Intro, no copier header). The patch does **not** work on *Tuff E Nuff* (USA).
2. Apply `Dead Dance (English) v1.0.bps` with Floating IPS (flips), beat or Rom Patcher JS. Always patch the original
   Japanese ROM, not one already patched.
3. Use an accurate emulator, such as Mesen or bsnes.

| ROM | Size | CRC32 | MD5 | SHA-1 |
|---|---|---|---|---|
| Before (Japanese) | 2,097,152 | 7019B1F1 | 5af5aabf004452af464bd5db35c337fa | 5e17e18650d046301b7579bcb0667f3f9b9c37c9 |
| After (English) | 4,194,304 | 95AF54AA | 327da0394e2d9b0d81d6a059c07d28dc | 51ab9a114601b2ff61bb6221e04faf423017d6cb |

## Cheats and codes

They are the original game's own and work with the patch.

- **Player 2 controls the rival.** In a fight against the CPU, player 1 pauses with Start. Both players press Select at exactly the
  same time, then player 1 presses Start. Do it again to turn it off. It works against Jado too.
- **Special attack level (1P vs 2P and VS CPU).** On SELECT STAGE, hold Select and press Start: you can choose the special attack
  level of each side, 1 to 4.
- **Change the buttons before a fight.** Hold Select while the story map or the stage screen is on.
- **Passwords for the last fight, against Jado:**

| Fighter | Easy | Normal | Hard |
|---|---|---|---|
| Syoh | 512306 | 463455 | 463635 |
| Zazi | 403255 | 403435 | 714544 |
| Kotono | 423235 | 734344 | 734524 |
| Vortz | 754144 | 754324 | 625473 |

<details>
<summary>How to see the endings (spoilers)</summary>

Each of the four fighters has an ending. You only see them on NORMAL and HARD, and the staff credits come after HARD.

![Ending](screenshots/08_ending.png)

</details>

## Known issues

- **Not tested on a real console.** If you try it on one, please open an [issue](../../issues) and say how it went.
- The voices were understood with an automatic transcription, so a subtitle may be wrong. Dolf's "ATTACK!" is a guess.
- One voice each of Beans and Jado seems to say something, but we could not tell what. Those have no subtitle.
- The Japanese characters painted on the floors and walls stay as they are: they are part of the scenery.

## How it was made

* The texts were taken out of the game, translated and put back, with a new font. The title cards were drawn again.
* The subtitles and the EXTRAS page are small new programs inside the game.
* Made with the help of **AI** (Claude, by Anthropic): translation, changes to the program and tools. No Japanese speaker
  has checked the translation, so there may be mistakes. If you find one, please open an [issue](../../issues) with a
  screenshot.
* The whole story was run from start to finish on Hard with each of the four fighters in the Mesen emulator, by an automatic
  test that compares every line on screen with the script.

## Credits

- **Ivan Ferrel**: idea, direction and playtesting.
- Made with the help of AI (Claude, by Anthropic): translation, hacking and tools.

## Legal

Unofficial, free, non-commercial fan patch, not affiliated with Jaleco or the current owners of the game. Dead Dance is
(c) 1993 Jaleco. The game is not included: you need your own copy. Please don't sell this patch and don't share patched ROMs.
