# Kouenji-Joshi-Soccer-2-Koi-wa-Nebagiba-Kouenji---English-Translation
Kouenji Joshi Soccer 2 — English Translation v1.0 RC1
# Project Kouenji 2 — English Translation v1.0 RC1

An unofficial English fan translation of **Kouenji Joshi Soccer 2: Koi wa Nebagiba Kouenji** (Nintendo DS, Japan).

**Status: release candidate — script translation coverage complete; full gameplay and language QA pending.**

## Screenshots

| Title Screen | English Story Dialogue |
|:---:|:---:|
| ![Title Screen](01-title-screen-hd.png) | ![Story Dialogue](02-story-dialogue-hd.png) |

| System Menu | English Dialogue |
|:---:|:---:|
| ![System Menu](03-system-menu-hd.png) | ![Karate Scene](04-karate-dialogue-hd.png) |

## Graphic Improvements

| English Main Menu | Improved Save/Load Interface |
|:---:|:---:|
| ![Main Menu](main-menu-buttons.png) | ![Save and Load](save-load-popups.png) |

### Improved Dialogue Font

![Font Comparison](font-comparison.png)

### Translated Map Locations

![Map Locations](translated-map-locations.png)

### Player Portraits

![Player Portraits](training-player-portraits.png)

### English Training Graphics

![Training](training-transitions.png)

*Gameplay screenshots captured using melonDS and upscaled for readability. Graphic previews were reconstructed from modified game assets.*


## Features

- English translation of all 21,278 Japanese-containing entries identified in the original game scripts.
- All nine main monthly chapters, alternate routes, endings, and bonus/item events processed.
- Compact English dialogue font with improved baseline alignment and up to 36 characters per line in the standard two-line layout.
- English interface improvements from previous releases, including save/load prompts, map labels and training banners.
- Optional artistic correction to Yuki's training portrait included in the cumulative patch.
- Original Japanese voice acting, music and movies retained.

## Changes in v1.0 RC1

| Content | Newly translated entries |
| --- | ---: |
| November | 757 |
| December | 2,448 |
| Bonus/item events and January | 456 |
| Total | 3,661 |

Also updates 18 non-Japanese punctuation/label entries and adds 51 compact font glyph pairs. Prior translated script entries and other filesystem resources are preserved relative to v0.9.6.

## Installation

1. Make a legally obtained backup of the original Japanese Nintendo DS cartridge. The game ROM is not included.
2. Open a BPS-compatible patcher, for example [ROM Patcher JS](https://www.marcrobledo.com/RomPatcher.js/).
3. Select the clean Japanese ROM (64 MiB, CRC32 `ED66FA19`) and `Kouenji2_EN_v1.0_RC1.bps`.
4. Apply the patch and save the resulting `.nds` file.
5. Back up your save data before testing. Use the same save filename as the patched ROM if required by your emulator. Prefer in-game saves over save states when changing versions; save compatibility has not been exhaustively tested.

## ROM checksums

| ROM | CRC32 | SHA-256 |
| --- | --- | --- |
| Clean Japanese | `ED66FA19` | `93f6801d3e34b9c93d763839a5006ef90472b0cc5530b0c3141d1efc15ae1a83` |
| v1.0 RC1 | `C57ED4B8` | `ed043da7fa41fa2aee0e85074f396e8147cdebe10f305b6798b8cfa1e16818ba` |

Patch file SHA-256 values are in `SHA256SUMS.txt`.

## Coverage and verification

- 21,359 script records examined; 21,278 contain Japanese in the original ROM.
- 0 original Japanese-containing script records remain byte-identical to their source.
- 3,661 new Japanese translations and 18 other changed entries independently read back and checked against the new translation table.
- New encoded strings decoded through the compact font map and matched against the English layout; previous font glyphs and script entries preserved.
- All 387 filesystem entries checked for bounds and overlap; non-script files unchanged relative to v0.9.6.
- Both patches reapplied and verified to produce identical 64 MiB output; ROM header CRC16 and BPS CRC32 validated.

This is a **binary and script-coverage verification**, not a guarantee of flawless gameplay or a fully proofread localization. Some English lines are condensed to fit the original display limits. Choice boxes, name boxes, graphical text outside the scripts, fonts, translations from earlier releases, event branches and save/load behavior still need runtime review. This candidate has not been played through in an emulator or on hardware by the patch builder.

## Reporting issues

Please include the patch version, hardware/emulator, chapter/week, location, character, and a screenshot or exact English line. For crashes, provide reproduction steps and whether the issue also occurs in the unmodified Japanese ROM. Do not attach ROM files to issue reports. Please mark story spoilers.

## Contributors

| Contributor | Role |
|---|---|
| [JuanchoGamer98](https://github.com/JuanchoGamer98) | Project Founder, Project Lead, Quality Assurance & Hardware Testing |
| [ChatGPT (OpenAI)](https://chatgpt.com/) | English Translation, ROM Hacking Assistance, Font Engineering, Graphic Editing & Technical Verification |

## Acknowledgements

This project was developed through a collaboration between
JuanchoGamer98 and ChatGPT, bringing Kouenji Joshi Soccer 2
to English-speaking players for the first time.


## Rights and distribution

Unofficial fan project, not affiliated with the original developers or publishers. Original game assets and rights belong to their respective owners. This release distributes BPS patches and documentation only, not a game ROM. Review applicable permissions and rights before redistributing. No claim of an open-source license over the original game or its assets is made.
