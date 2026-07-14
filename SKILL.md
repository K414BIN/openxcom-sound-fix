    name: openxcom-sound-fix
    description: Fix "No available audio device" / silent audio in OpenXcom (and Brutal-OXCE / OXCE / OpenXcom
    Extended) on modern Windows. Caused by SDL 1.2 (DirectSound) failing to open a device when many audio endpoints
    exist. Fix = replace SDL.dll with sdl12-compat + ship a real SDL2.dll alongside.


    OpenXcom Sound Fix

    Symptom
    Game launches, video works, but no sound. In openxcom.log:

    [ERROR] No available audio device
    [WARN]  Sound device failed, audio disabled.

    Or in-game Audio settings show "sound card not detected".

    Root cause
    OpenXcom links SDL 1.2, which uses legacy DirectSound. On modern Windows with
    many audio endpoints (multiple HDMI monitors, Bluetooth headsets, virtual cables),
    SDL1 fails to open the default device and disables audio. Making Realtek the default
    device in Windows often does NOT help. Bluetooth off does NOT help.

    Fix (verified working)
    Replace the game's SDL.dll with sdl12-compat (emulates SDL 1.2 on top of SDL2,
    using WASAPI) and place a real SDL2.dll next to it. SDL_mixer.dll is left original.

    Files
    - Download sdl12-compat (win32-x64) from official SDL GitHub releases.
      It contains SDL.dll AND a compatible SDL2.dll.
    - Or download SDL2 separately (must be 2.x, NOT 3.x) if the compat bundle's SDL2 is thin.
    - Backup the original SDL.dll first (rename to SDL.dll.orig).

    Steps
    1. Close the game.
    2. Backup original SDL.dll (keep for rollback).
    3. Copy SDL.dll from sdl12-compat into the game folder (overwrites old SDL.dll).
    4. Copy a real SDL2.dll (2.x) into the same folder.
    5. Launch game — sound works.

    Rollback
    Restore SDL.dll.orig over SDL.dll and delete SDL2.dll.

    Pitfalls
    - Do NOT use SDL 2.x as SDL.dll directly — ABI mismatch, game won't start.
    - Do NOT use SDL 3.x — incompatible.
    - The SDL2.dll shipped inside some sdl12-compat zips is a thin stub; if the game
      errors "Failed loading SDL2 library" / 0xc0000142, use a full SDL2 2.x build instead.
    - Applies per-install: repeat for every OpenXcom/OXCE copy (e.g. Brutal-OXCE, OpenXcom).
