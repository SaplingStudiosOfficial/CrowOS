# CrowOS for RG43H Pro and RG52 Mini

**[Open downloads and installation notes](https://github.com/SaplingStudiosOfficial/CrowOS-Releases/releases/tag/crowos-test1-rc3)**

Choose the ZIP that matches the model printed on your handheld. Each ZIP contains one complete SD card image. GitHub's automatic source code archives contain documentation only.

| Handheld | Download under Assets |
| --- | --- |
| RG43H Pro | [CrowOS-RG43H-Pro-Test1-RC3.zip](https://github.com/SaplingStudiosOfficial/CrowOS-Releases/releases/download/crowos-test1-rc3/CrowOS-RG43H-Pro-Test1-RC3.zip) |
| RG52 Mini | [CrowOS-RG52-Mini-Test1-RC3.zip](https://github.com/SaplingStudiosOfficial/CrowOS-Releases/releases/download/crowos-test1-rc3/CrowOS-RG52-Mini-Test1-RC3.zip) |

## Before you install

RC3 is an experimental prerelease. The images passed offline integrity checks, but have not been verified on hardware. Keep your working card. Both builds use permissive SELinux. RC3 defaults to USB File Transfer (MTP) when unlocked after setup. USB debugging is off by default. The Mini no longer requests root ADB at startup. Test offline, avoid personal accounts, use trusted USB connections and check that USB debugging is off after first boot.

1. Extract the correct ZIP. Flash the `.img` to a spare microSD card of 8 GB or larger with write verification. **Flashing erases the selected card.** Decline Windows format prompts.
2. Insert the card with the handheld powered off. Power on and allow first-time setup and any automatic restart to finish.
3. Unlock the handheld and connect a USB data cable to a trusted computer. Add your own games to the matching folder inside `ROMs` using USB File Transfer. Folders include `NES`, `GB`, `GBC`, `GBA`, `SNES`, `PSX`, `PSP` and `Dreamcast`. Supply any required firmware in `BIOS` or `BIOS/dc`.
4. Use **Sync** in Daijishō if games don't appear. Grant access to the matching folder if Android asks.

RC2 and RC3 disable the confirmation before closing an emulator. Save your game before switching titles. If you already use RC1, turn on **Daijishō → Settings → Library → Disable players warnings** for the same change without reflashing.
