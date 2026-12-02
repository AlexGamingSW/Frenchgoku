<img width="4604" height="4110" alt="image" src="https://github.com/user-attachments/assets/c5130f66-5016-4f5d-97a5-1db259f2d81f" />


# Rhythm Paradise Advance (Français) :
Un patch de localisation française pour le jeu Rhythm Tengoku sorti sur Game Boy Advance. « Rhythm Paradise Advance (Français) » cherche à adapter aussi fidèlement que possible les textes, les illustrations et les voix, tout en gardant une cohérence avec la traduction française des autres jeux de la série Rhythm Paradise. 
Ce projet est basé sur le travail de l'équipe derrière le patch anglais « Rhythm Heaven Advance ».

## Télécharger le patch
- Depuis [GameBanana](https://gamebanana.com/mods/730807)
- Depuis [ROMhacking.net](https://www.romhacking.net/translations/7912/)

## Installation

### Requirements

- A legally obtained ROM of *Rhythm Tengoku* **(Rev 0)** with CRC32 checksum: `349D7025`
- A ROM patcher tool (recommended: [ROM Patcher JS](https://www.marcrobledo.com/RomPatcher.js/))

### Steps

1. Download the latest `.bps` patch file from the [Releases](https://github.com/RHAdvance/RhythmHeavenAdvance/releases) page or download the latest nightly page at [our website](https://rhadvance.github.io/)
2. Open your BPS patcher tool
3. Select your *Rhythm Tengoku* ROM
4. Apply the downloaded patch
5. Load the patched ROM in your emulator or flashcard

## Building from Source

### Prerequisites

All platforms require:
- A legally obtained ROM of *Rhythm Tengoku* **(Rev 0)** (CRC32: `349D7025`)
- Git
- Python 3

### Platform setup

#### Windows

Use the [Linux instructions](#linux) via Windows Subsystem for Linux (WSL). Debian or Ubuntu distributions are recommended.

To set up WSL:
```bash
wsl --install
```

Then use the Linux setup below, followed by the build instructions.

#### Linux

Install the required packages (Ubuntu/Debian):
```bash
sudo apt update
sudo apt install build-essential binutils-arm-none-eabi git libpng-dev ffmpeg python3
```

Install devkitPro:
```bash
wget https://www.shaffy.fr/install-devkitpro-pacman
chmod +x ./install-devkitpro-pacman
sudo ./install-devkitpro-pacman
```

#### macOS

Install [Homebrew](https://brew.sh/) if you haven't already, then install the required packages:
```bash
xcode-select --install
brew install libpng ffmpeg python
```

Download `devkitpro-pacman-installer.pkg` from the [devkitPro/pacman releases](https://github.com/devkitPro/pacman/releases), then install it:
```bash
sudo installer -pkg /path/to/devkitpro-pacman-installer.pkg -target /
```

Open a new terminal after installing devkitPro pacman, or add it to your current shell:
```bash
export PATH=/opt/devkitpro/pacman/bin:$PATH
```

### Build instructions

#### Set environment variables

Set the devkitPro environment variables:
```bash
export DEVKITPRO=/opt/devkitpro
export DEVKITARM=/opt/devkitpro/devkitARM
export DEVKITPPC=/opt/devkitpro/devkitPPC
```

To keep these settings for future terminals, add them to your shell profile. For the default macOS shell:
```bash
echo 'export DEVKITPRO=/opt/devkitpro' >> ~/.zshrc
echo 'export DEVKITARM=/opt/devkitpro/devkitARM' >> ~/.zshrc
echo 'export DEVKITPPC=/opt/devkitpro/devkitPPC' >> ~/.zshrc
echo 'export PATH=/opt/devkitpro/pacman/bin:$PATH' >> ~/.zshrc
```

If your shell is bash, use `~/.bashrc` instead of `~/.zshrc`.

#### Install GBA development tools

```bash
sudo dkp-pacman -Sy
sudo dkp-pacman -S gba-dev
```

#### Clone and build

1. **Clone this repository:**
   ```bash
   git clone https://github.com/RHAdvance/RhythmHeavenAdvance.git
   ```

2. **Set up agbcc:**
   ```bash
   git clone https://github.com/pret/agbcc.git
   cd agbcc
   ./build.sh
   ./install.sh ../RhythmHeavenAdvance
   cd ../RhythmHeavenAdvance
   ```

3. **Place your ROM:**
   - Copy your *Rhythm Tengoku* ROM into the project root directory
   - Rename it to `baserom.gba` (or as specified in the Makefile)

4. **Build the project:**
   On Linux:
   ```bash
   make -j$(nproc)
   ```

   On macOS:
   ```bash
   make -j$(sysctl -n hw.logicalcpu)
   ```

The built ROM will be generated at `build/rhythmheavenadvance.gba`.

To create a BPS patch instead, install [Floating IPS](https://github.com/Alcaro/Flips), make sure `flips` is in your `PATH`, then run:
```bash
make patch
```

The patch will be generated at `build/rhythmheavenadvance.bps`.

## Crédits
Retrouvez les crédits de l'équipe française à [cette adresse](CREDITS.md) !

## Contact

- **Discord :** [Doublage FR Rhythm Paradise](https://discord.com/invite/chMt7HsKDW)
- **Assistance via GitHub :** [Signaler un problème](https://github.com/AlexGamingSW/Frenchgoku/issues)

## Clause de non-responsabilité

Ceci est un projet créé par des fans et n'est pas affilié à Nintendo. Toutes les marques et droits d’auteur appartiennent à leurs propriétaires respectifs. Ce patch est destiné à un usage personnel uniquement, avec un exemplaire du jeu obtenu légalement.

Il est INTERDIT de redistribuer ce patch à des fins commerciales.

Tous les droits relatifs aux ressources ou au code source de Rhythm Tengoku sont réservés par les auteurs originaux et par Nintendo.
