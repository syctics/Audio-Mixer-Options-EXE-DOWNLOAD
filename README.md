# L4D2 Audio Mixer – 52 sound sliders for Left 4 Dead 2

Raise, lower or mute individual sounds in Left 4 Dead 2. Adds **Options > Audio Mixer** to the main menu with 52 sliders from 0% (muted) to 200%.

No Python, no launch options, nothing to type: subscribe on the Workshop, download one program, click PLAY.

## Download

| What | Where |
|---|---|
| The menu (add-on) | [Steam Workshop page](PASTE-WORKSHOP-LINK-HERE) – click **Subscribe** |
| The program | **[L4D2_Audio_Mixer.exe](https://github.com/syctics/LFD2-Audio-Mixer-Options-Helper/releases/latest/download/L4D2_Audio_Mixer.exe)** (Windows, about 12 MB) |
| Program + install guide as a zip | [L4D2_Audio_Mixer.zip](https://github.com/syctics/LFD2-Audio-Mixer-Options-Helper/releases/latest/download/L4D2_Audio_Mixer.zip) |

You need both: the game can't change sound levels from a menu by itself, so the small program does that part.

## What you can change

- Each special infected: Hunter, Smoker, Boomer, Charger, Spitter, Jockey, Witch
- Tank voice, Tank music, Tank rocks and punches
- Horde music, finale music and other music
- Car alarms, alarms and sirens, lifts, fireworks, thunder
- Door break-ins, guns, melee and shoves, taking damage
- Each survivor's voice, and more

Every slider has a description, and each change plays a sample so you can hear the new level.

## Install (about 1 minute)

1. **Subscribe** to the Audio Mixer on the [Steam Workshop](PASTE-WORKSHOP-LINK-HERE).
2. Close the game, download **L4D2_Audio_Mixer.exe** (link above) and double-click it.
3. If Windows shows *"Windows protected your PC"*, click **More info**, then **Run anyway**. This shows up for any new program that isn't from a big company.
4. Click **OK**. It adds an "L4D2 Audio Mixer" shortcut to your desktop and Start menu, and a small window opens.
5. Optional, recommended: tick **Start the Audio Mixer when I press Play in Steam**. Steam restarts once; after that Steam's normal Play button starts the mixer too. Your own launch options are kept.
6. Press **PLAY LEFT 4 DEAD 2**.

You can delete the downloaded file afterwards; the program keeps its own copy for the shortcut.

## How to use

- Main menu > **Options > Audio Mixer**.
- Drag a slider: 0% = muted, 100% = normal, 200% = twice as loud.
- Changes apply at the main menu, so set them before joining a game.
- **DONE** keeps your changes, **CANCEL** puts the sliders back.
- Your levels are saved and stay applied every time you play.

## Good to know

- **Gamepad players:** the sliders store their values in unused controller sensitivity settings. Uninstalling puts your originals back.
- Don't put `-netconport` or `-netconpassword` in your launch options; the program adds them itself.
- Mods that change the same menus (Options list, pause menu, Audio/Video screen) can clash with this one.
- English menus only. Windows only.
- Not subscribed? The program carries its own copy of the menu and uses that, but the Workshop copy gets updates automatically.
- Problems? Look in `%LOCALAPPDATA%\L4D2 Audio Mixer\helper_log.txt` (paste that path into the File Explorer address bar).

## Uninstall

Close the game, then click **Uninstall** at the bottom of the program's window (or Windows Settings > Apps > Installed apps > L4D2 Audio Mixer > Uninstall). It puts your sound levels and controller settings back, takes itself out of Steam's launch options and deletes the shortcuts. Then unsubscribe on the Workshop.

## How it works

The menu add-on adds the Audio Mixer screen. Its sliders are stored in spare game settings. The program talks to the game through the game's own console port (`-netconport`, local to your PC only), reads the sliders, and writes your levels into a small add-on (`left4dead2\addons\audiomixer.vpk`) that the game reloads at the main menu. It never touches the game's memory.
