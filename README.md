<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="images/logo-light.png">
    <img src="images/logo.png" alt="Porto logo" width="420">
  </picture>
</p>

# Porto

Porto is a compatibility layer and launcher for Windows. It translates what one Xbox Series game, from your own copy, asks of the console into what your PC understands. It is a proof of concept, in beta.

**[Download the latest release](../../releases)** | **[Discord](https://discord.gg/moesuito)**

Porto has no game files, and we don't help anyone get them. You need your own copy of the game.

## Screenshots

<p align="center">
  <img src="images/main.png" alt="The launcher's main screen, with the Play and Settings buttons" width="49%">
  <img src="images/setup.png" alt="First setup: the game's folder, quality, controls and the Start button" width="49%">
  <img src="images/settings.png" alt="Settings: picture options and folders" width="49%">
  <img src="images/logs.png" alt="The message shown after the logs are saved, with a button that opens Discord" width="49%">
</p>

## Download

Both files are on the [releases page](../../releases). They hold the same program, so you need only one.

| File | What it is |
|---|---|
| `Porto-Setup-<version>.exe` | Installer. It installs Porto for your Windows user only and makes the shortcuts. |
| `Porto-Portable-<version>.zip` | Portable. Extract it anywhere except the game's folder, then open `Porto Launcher.exe`. |

To check that your download is complete and unchanged, open PowerShell in the folder where you saved it and run the line for your file:

```powershell
Get-FileHash .\Porto-Setup-*.exe -Algorithm SHA256
Get-FileHash .\Porto-Portable-*.zip -Algorithm SHA256
```

Compare the result with the SHA-256 on the release's page. If they differ, delete the file and download it again.

## Requirements

| Part | What you need |
|---|---|
| Windows | Windows 10 or 11, 64-bit |
| Graphics card | One with hardware ray tracing: NVIDIA RTX 20 series or newer, AMD RX 6000 series or newer, or Intel Arc |
| Video memory | 6 GB or more |
| RAM | 16 GB or more; 32 GB recommended |
| Storage | An SSD with at least 15 GB free |
| Game | Your own copy |

## First start

1. Open the launcher and choose the folder of your copy of the game.
2. If you have an earlier compatible install, the launcher finds it and offers to copy your saves. Porto makes a cache of its own.
3. Press **Start**, then **Play**.

The first time, Porto prepares the game's shaders for your graphics card. This takes from 15 minutes to a little over an hour, depending on your PC. It happens once, and again after a graphics driver or Porto update.

If the game closes the first time the world loads, open it again.

## What Porto does

[DIFFERENCES.md](DIFFERENCES.md) lists, in plain words, what Porto adds to the free software it builds on, and what each part gives you.

## Settings

Porto chooses the first settings for your PC's hardware. You can change the main ones in the launcher, under **Settings**. **Best for this PC** goes back to the choice made for your hardware.

**Settings, Experimental** holds features that are not proven yet. They are off until you turn them on, and the launcher offers them once after an update. If you try them, please send us your logs afterwards.

In the game, press **F10** to see all the settings. Upscaling is DLSS, FSR or XeSS, chosen in the launcher or in F10.

## Updates

The launcher looks for a new version in this repository each time it opens. There are two channels:

- **Beta** includes the pre-releases. You get changes sooner, with more problems.
- **Stable** has only the full releases.

A new version is installed only when you press **Update**.

## Privacy and safety

- The game layer (`porto.exe`) never connects to the internet. It also blocks the game's own connections outside your PC.
- The launcher connects only to GitHub, for updates. The Discord button opens your browser.
- There is no telemetry. Logs stay on your PC until you send them.
- Porto installs no service and no driver, and nothing starts with Windows.
- Porto doesn't need administrator rights, with one exception. On PCs with an NVIDIA card it changes one driver setting, once, and Windows asks you first.
- The files are not code-signed yet, so Windows SmartScreen may show a warning. Download Porto only from this repository, and check the SHA-256 before you open it.

## Known issues

- This is a beta, so expect problems.
- The first start is long, because of the shaders.
- On some AMD cards, the game may close the first time you enter the world. Open it again.
- Cards with 8 GB of video memory run with their memory full.
- On 16 GB PCs, the first start may close and reopen the game once, by itself, to give memory back. This is new in 0.1.5 and not tested on a real 16 GB PC yet.

## Help

1. In the launcher, open **Settings** and press **Save logs**.
2. Send the file on our [Discord](https://discord.gg/moesuito) and say what happened.

## Credits

Porto builds on free software by other people, under GPL-3.0-or-later. Most of the layer that runs the game is their work, not ours. `NOTICE.txt` and the `licenses` folder in every download name it, with the other software inside and the licences. Thank you all.

### Porto's contributors

Everyone who wrote, tested, measured or reported something for Porto, in alphabetical order:

[Alanls-mx](https://github.com/Alanls-mx), [Baronesy](https://github.com/Baronesy), [Buno-o](https://github.com/Buno-o), [CodigoRoxo](https://github.com/CodigoRoxo), [contadetestes17-art](https://github.com/contadetestes17-art), [DuarttBR](https://github.com/DuarttBR), [edoardu](https://github.com/edoardu), [eipastel](https://github.com/eipastel), [GabrielAndrade419](https://github.com/GabrielAndrade419), [hexcess](https://github.com/hexcess), [jabur42](https://github.com/jabur42), [Jhon-Ross](https://github.com/Jhon-Ross), [jorge-dev1](https://github.com/jorge-dev1), [julianu37](https://github.com/julianu37), [KidNamite](https://github.com/KidNamite), [L3Nan](https://github.com/L3Nan), [LeonardoRCB](https://github.com/LeonardoRCB), [letPablo](https://github.com/letPablo), [LightzzN0C0DE](https://github.com/LightzzN0C0DE), [lucassoarescode](https://github.com/lucassoarescode), [mateuscolli](https://github.com/mateuscolli), [MatheusNC](https://github.com/MatheusNC), [mathz11](https://github.com/mathz11), [moesuito](https://github.com/moesuito), [Mrppkk](https://github.com/Mrppkk), [NiceFeatures](https://github.com/NiceFeatures), [nicolasferreiraxn](https://github.com/nicolasferreiraxn), [OnlyMaybe2030](https://github.com/OnlyMaybe2030), [paodequeijo616](https://github.com/paodequeijo616), [PedrinGoD](https://github.com/PedrinGoD), [PedroHRamos](https://github.com/PedroHRamos), [Personed](https://github.com/Personed), [rafaelrabaco](https://github.com/rafaelrabaco), [rerison00](https://github.com/rerison00), [robertoeb](https://github.com/robertoeb), [shad0w77-code](https://github.com/shad0w77-code), [silviohmartins](https://github.com/silviohmartins), [telleszin](https://github.com/telleszin), [vjsl](https://github.com/vjsl), [wagney](https://github.com/wagney), [Xurimga](https://github.com/Xurimga), [ZsharkZZ](https://github.com/ZsharkZZ).

### Third parties

- [Qt 6](https://www.qt.io), used by the launcher. LGPL-3.0. Its libraries are the separate `Qt6*.dll` files, which you can replace with compatible ones.
- [CXX-Qt](https://github.com/KDAB/cxx-qt), by KDAB. MIT or Apache-2.0.
- [NVIDIA DLSS](https://github.com/NVIDIA/DLSS), by NVIDIA Corporation. NVIDIA RTX SDKs License.
- [AMD FSR](https://gpuopen.com/fidelityfx-superresolution/), by Advanced Micro Devices. MIT.
- [SDL 3](https://www.libsdl.org), by Sam Lantinga and contributors, for game controllers, with the button layouts of [SDL_GameControllerDB](https://github.com/mdqinc/SDL_GameControllerDB). zlib.
- [DirectX 12 Agility SDK](https://devblogs.microsoft.com/directx/directx12agility/), by Microsoft, under Microsoft's licence.
- [Inno Setup](https://jrsoftware.org/isinfo.php), by Jordan Russell and Martijn Laan, which makes the installer.

## Licence

Porto is licensed under the [GNU General Public License, version 3 or later](https://www.gnu.org/licenses/gpl-3.0.html), as the software it builds on is. The third-party files above keep their own licences.

The source code of each release is given to anyone who asks for it on our [Discord](https://discord.gg/moesuito).

Porto is an independent project. It is not affiliated with or endorsed by the game's publisher or Microsoft.
