# MWC Localization Core Wiki

MWC Localization Core is an [MSCLoader](https://www.nexusmods.com/mywintercar/mods/3) plugin for **My Winter Car** that turns the game's English text into your language without touching any game code. As a translator, you write a few plain `.txt` files and optionally ship a `fonts.unity3d` asset bundle; the plugin handles the rest at runtime.

This wiki is written for **translators and language-pack creators**. If you only want to play the game in a localized language, the relevant download is on [NexusMods](https://www.nexusmods.com/mywintercar/mods/197) — you do not need any of this.

## Start here

New to the plugin? Read **[[Quick Start]]** first. It walks you from "I have the template files" to "the first line is translated in-game" in roughly ten minutes.

## What the plugin can do

- **Automatic translation** — scans every TextMesh in every scene and substitutes translations from your dictionary.
- **Configurable fonts** — map each original game font to a custom font asset for proper non-Latin rendering (Korean, Japanese, Chinese, Cyrillic, etc.).
- **Per-path text adjustments** — nudge position, size, line spacing, or width for individual UI elements when translated text doesn't fit.
- **Texture replacement** — swap images that have text baked in (driver's licence, rally card, signs, overlays) for localized PNGs.
- **Live reload** — press **F8** in-game to reload every translation file and font mapping without restarting.
- **Magazine and teletext support** — special handling for the classifieds magazine and TV teletext pages, which the game otherwise overwrites every frame.
- **My Summer Car compatibility** — re-use your existing MSC translation file as a base, then override anything MWC-specific.
- **Mod content slot** — keep mod-specific lines in a separate file so they don't clutter the main translation.

## All wiki pages

**Getting started**
- [[Quick Start]]

**Translation files**
- [[Configuration|config-txt]] — `config.txt`
- [[translate.txt|translate-txt]] — main UI translations
- [[translate_magazine.txt|translate-magazine-txt]] — classifieds magazines
- [[translate_teletext.txt|translate-teletext-txt]] — TV teletext and chat
- [[Optional Translation Files|optional-translation-files]] — `translate_msc.txt`, `translate_mod.txt`
- [[Translation Patterns|translation-patterns]] — `{0}` / `{1}` placeholders

**Advanced**
- [[Text Adjustments|text-adjustments]] — position, font size, spacing, width
- [[Testing & Debugging|testing-and-debugging]] — F8 reload workflow and common issues
- [[Creating font assetbundle|creating-font-asset]]
- [[Creating texture pack|creating-texture-pack]] — replace text baked into images
- [[Setting up development environment]]

**Community**
- [[Contributing Translations|contributing-translations]]

## Outside the wiki

- [README](https://github.com/potatosalad775/MWC_Localization_Core/blob/main/README.md) — single-page overview on GitHub.
- [NexusMods page](https://www.nexusmods.com/mywintercar/mods/197) — end-user download and release notes.
- [GitHub Issues](https://github.com/potatosalad775/MWC_Localization_Core/issues) — bug reports and feature requests.
- [Shared translation spreadsheet](https://docs.google.com/spreadsheets/d/1ZNTihmKPH3VMAXhyhty9jDmmzXz4qbWcfyJ1ZV2fbGY) — central place where translators across languages compare strings.
