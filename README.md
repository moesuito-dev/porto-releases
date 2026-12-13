<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="images/logo-light.png">
    <img src="images/logo.png" alt="Porto logo" width="420">
  </picture>
</p>

# Porto

Porto is a compatibility layer and launcher for Windows that runs your own copy of a console game on your PC. It is a private proof of concept, in beta.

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
2. If you already used larp, the launcher finds it and offers to copy your saves and to use its cache where it is. Keep the larp folder if you do.
3. Press **Start**, then **Play**.

The first time, Porto prepares the game's shaders for your graphics card. This takes from 15 minutes to a little over an hour, depending on your PC. It happens once, and again after a graphics driver or Porto update.

If the game closes the first time the world loads, open it again.

## What Porto does differently

Porto is a fork of larp, with its own launcher. [DIFFERENCES.md](DIFFERENCES.md) lists what it does that larp does not, in plain words.

## Settings

Porto chooses the first settings for your PC's hardware. You can change the main ones in the launcher, under **Settings**. **Best for this PC** goes back to the choice made for your hardware.

In the game, press **F10** to see all the settings.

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

## Help

1. In the launcher, open **Settings** and press **Save logs**.
2. Send the file on our [Discord](https://discord.gg/moesuito) and say what happened.

## Credits

Porto exists because of the work of many people. Thank you all.

### larp

Porto is built on [larp](https://github.com/larpcity/larp) v1.3.0 (LarpCity), by [gamingwithhomie](https://github.com/gamingwithhomie) and contributors, under GPL-3.0-or-later. Most of the game layer is their work.

The people larp thanks in its own credits: [860776819](https://github.com/860776819), [ambrosia-works](https://github.com/ambrosia-works), [az1111mb](https://github.com/az1111mb), [Bud-Open](https://github.com/Bud-Open), [cadae](https://github.com/cadae), [compl3xity1337](https://github.com/compl3xity1337), [DriifterSelf](https://github.com/DriifterSelf), [Dyll-Dot](https://github.com/Dyll-Dot), [erdtreefaithful](https://github.com/erdtreefaithful), [ExzoTikStyle](https://github.com/ExzoTikStyle), [greedtv92](https://github.com/greedtv92), [H-Bole](https://github.com/H-Bole), [HolyRoses](https://github.com/HolyRoses), [IndianStalker](https://github.com/IndianStalker), [iws322112](https://github.com/iws322112), [kadiratesdev](https://github.com/kadiratesdev), [Kal0s-design](https://github.com/Kal0s-design), [Kassadd](https://github.com/Kassadd), [kirksw](https://github.com/kirksw), [Lakanya](https://github.com/Lakanya), [Logan1h](https://github.com/Logan1h), [Logard0](https://github.com/Logard0), [Lynat1k](https://github.com/Lynat1k), [Magn-coder](https://github.com/Magn-coder), [mikakod](https://github.com/mikakod), [Omnicrash](https://github.com/Omnicrash), [owsware](https://github.com/owsware), [prikhi](https://github.com/prikhi), [r32601366](https://github.com/r32601366), [rtho782](https://github.com/rtho782), [Sans0001010](https://github.com/Sans0001010), [SheppardX](https://github.com/SheppardX), [Skilletz-ttv](https://github.com/Skilletz-ttv), [smacket-dev](https://github.com/smacket-dev), [snakeed](https://github.com/snakeed), [Spo7ty](https://github.com/Spo7ty), [SteamEngineAmur](https://github.com/SteamEngineAmur), [talfour](https://github.com/talfour), [unluckiestly](https://github.com/unluckiestly), [vanya890](https://github.com/vanya890), [weidana678-star](https://github.com/weidana678-star), [Wraithstalker90](https://github.com/Wraithstalker90), [yyc160](https://github.com/yyc160), [ZerefDragnee1l](https://github.com/ZerefDragnee1l), Mitto, NotPecunia and Xinsys. Many more are on [larp's list of contributors](https://github.com/larpcity/larp/graphs/contributors).

### The projects larp comes from

- **CNF's larp**, the original base of larp, by CNF. GPL-3.0-or-later.
- **VIctory**, by Marvisak and contributors. GPL-3.0-or-later.
- **[Darner](https://github.com/tyr0nsur/Darner)**, by [tyr0nsur](https://github.com/tyr0nsur) and contributors. GPL-3.0-or-later.
- **FoxHound**, a fork of VIctory, by its authors and contributors.
- **Other forks of VIctory** that larp's code names: VIctory-xmem (lobomfz), victory-8gb (CuteBooty), ReVIctory (staticman256), VIctory-RTX, longroad and DexNom's work.
- **Forks of larp** that larp credits: larp-amd ([iceboerg00](https://github.com/iceboerg00) and [Bov3rs](https://github.com/Bov3rs)), VIda-LARP ([Zelbrad](https://github.com/Zelbrad)) and larp-amd-linux ([StormicK](https://github.com/StormicK) and [MrStuffnStuff](https://github.com/MrStuffnStuff)).
- **XCL**, by ivall and contributors, which larp used as a reference for behaviour. GPL-2.0-only.

### Porto's contributors

Everyone who wrote, tested, measured or reported something for Porto, in alphabetical order:

[Alanls-mx](https://github.com/Alanls-mx), [Baronesy](https://github.com/Baronesy), [Buno-o](https://github.com/Buno-o), [CodigoRoxo](https://github.com/CodigoRoxo), [contadetestes17-art](https://github.com/contadetestes17-art), [DuarttBR](https://github.com/DuarttBR), [edoardu](https://github.com/edoardu), [eipastel](https://github.com/eipastel), [GabrielAndrade419](https://github.com/GabrielAndrade419), [hexcess](https://github.com/hexcess), [jabur42](https://github.com/jabur42), [Jhon-Ross](https://github.com/Jhon-Ross), [jorge-dev1](https://github.com/jorge-dev1), [julianu37](https://github.com/julianu37), [KidNamite](https://github.com/KidNamite), [L3Nan](https://github.com/L3Nan), [LeonardoRCB](https://github.com/LeonardoRCB), [letPablo](https://github.com/letPablo), [LightzzN0C0DE](https://github.com/LightzzN0C0DE), [lucassoarescode](https://github.com/lucassoarescode), [mateuscolli](https://github.com/mateuscolli), [MatheusNC](https://github.com/MatheusNC), [mathz11](https://github.com/mathz11), [moesuito](https://github.com/moesuito), [Mrppkk](https://github.com/Mrppkk), [NiceFeatures](https://github.com/NiceFeatures), [nicolasferreiraxn](https://github.com/nicolasferreiraxn), [OnlyMaybe2030](https://github.com/OnlyMaybe2030), [paodequeijo616](https://github.com/paodequeijo616), [PedrinGoD](https://github.com/PedrinGoD), [PedroHRamos](https://github.com/PedroHRamos), [Personed](https://github.com/Personed), [rafaelrabaco](https://github.com/rafaelrabaco), [rerison00](https://github.com/rerison00), [robertoeb](https://github.com/robertoeb), [shad0w77-code](https://github.com/shad0w77-code), [silviohmartins](https://github.com/silviohmartins), [telleszin](https://github.com/telleszin), [vjsl](https://github.com/vjsl), [wagney](https://github.com/wagney), [Xurimga](https://github.com/Xurimga), [ZsharkZZ](https://github.com/ZsharkZZ).

### Third parties

- [Qt 6](https://www.qt.io), used by the launcher. LGPL-3.0. Its libraries are the separate `Qt6*.dll` files, which you can replace with compatible ones.
- [CXX-Qt](https://github.com/KDAB/cxx-qt), by KDAB. MIT or Apache-2.0.
- [NVIDIA DLSS](https://github.com/NVIDIA/DLSS), by NVIDIA Corporation. NVIDIA RTX SDKs License.
- [AMD FSR](https://gpuopen.com/fidelityfx-superresolution/), by Advanced Micro Devices. MIT.
- [DirectX 12 Agility SDK](https://devblogs.microsoft.com/directx/directx12agility/), by Microsoft, under Microsoft's licence.
- [Inno Setup](https://jrsoftware.org/isinfo.php), by Jordan Russell and Martijn Laan, which makes the installer.

## Licence

Porto is licensed under the [GNU General Public License, version 3 or later](https://www.gnu.org/licenses/gpl-3.0.html), as larp is. The third-party files above keep their own licences.

The source code of each release is given to anyone who asks for it on our [Discord](https://discord.gg/moesuito).

Porto is not affiliated with or endorsed by Rockstar Games, Take-Two Interactive or Microsoft.
