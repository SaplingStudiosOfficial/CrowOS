# CrowOS • One microSD, two handhelds

**Start a game on the RG43H Pro. Pick it up on the RG52 Mini.** Flash CrowOS RC4 once and move the same card back and forth. Your games, saves and settings travel with it. CrowOS automatically selects the display profile at startup. No switching app, second install or save transfers.

**[Download CrowOS-RC4-Swap.zip](https://github.com/SaplingStudiosOfficial/CrowOS/releases/download/crowos-rc4-swap/CrowOS-RC4-Swap.zip)** · [Release notes and checksums](https://github.com/SaplingStudiosOfficial/CrowOS/releases/tag/crowos-rc4-swap)

## How to swap

Save in-game, quit the emulator and shut down completely. Wait for the power light to go out. Move the microSD to the other powered-off handheld and turn it on. Open the game and load your save. **Never remove the card while playing or sleeping.**

## Before you flash

Fresh installs on both handhelds and swapping the card between them were confirmed on the Test 4 build. RC4 keeps its boot files unchanged. The only functional change is that first setup now requests All files access for CrowPSP the same way it does for RetroArch, plus Android read and write permissions. This change was checked offline and still needs confirmation on hardware.

Detection relies on the original internal firmware on the two tested units. Different firmware may start the stock OS or fail to boot. Avoid cross-flashed devices. Keep your working card and back up your saves. RC4 uses permissive SELinux and requests broad shared storage access to emulators. Use trusted USB connections, avoid personal accounts and check that USB debugging is off. USB defaults to File Transfer when unlocked after setup.

## Install once

1. Extract `CrowOS-RC4-Swap.zip` (skip GitHub’s source code archives). Flash the `.img` to a spare microSD card of 8 GB or larger with write verification. **Flashing erases the selected card.** Decline Windows format prompts.
2. Insert the card with the handheld powered off. Power on and allow first-time setup and any automatic restart to finish.
3. Unlock the handheld and connect a USB data cable to a trusted computer. Add your own games to the matching folder inside `ROMs` using USB File Transfer. Folders include `NES`, `GB`, `GBC`, `GBA`, `SNES`, `PSX`, `PSP` and `Dreamcast`. Supply any required firmware in `BIOS` or `BIOS/dc`.
4. Use **Sync** in Daijishō if games don't appear. Grant access to the matching folder if Android asks.


Daijishō closes the previous emulator without a confirmation prompt. Save before switching games.

## Older device-specific downloads

[RC3 for individual handhelds](https://github.com/SaplingStudiosOfficial/CrowOS/releases/tag/crowos-test1-rc3) remains available. Choose the ZIP for your model if you need that version. The two RC3 images are device-specific.
