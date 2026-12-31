![AQRIO](images/aqrio.jpg)

# AQRIO

AQRIO translates games on screen while you play. It reads the text in the game window, removes it and writes the translation in the same place, in the game's own font, size and color.

It runs on your PC, works with games streamed through GeForce NOW and never touches the game's files.

### [Download AQRIO for Windows](https://github.com/nStress/AQRIO/releases/latest)

Version 2.2.0, 1.2 GB. English to Romanian works right after you install it, with no account, no API key and no internet connection.

![The same scene twice: the original English subtitle, then the Romanian one AQRIO put in its place](images/before-after.jpg)

*Real output of the AQRIO engine on a demo scene.*

## What it does

- **Replaces the original text.** The old letters are cut out and the background behind them is rebuilt, so you don't read two subtitles on top of each other.
- **Keeps the look of the game.** Font, size, color, outline and position follow the original, including answer lists and dialogue boxes.
- **Translates dialogue or everything.** Stick to subtitles and answers, or include menus too.
- **Stays consistent.** Every game has its own glossary for names and terms. Fix a line once in History and the game uses your version from then on.
- **Works offline.** Reading and translating both run locally. Online services are optional.
- **Speaks more languages.** It reads games in 24 languages and translates into 30.

![The Home page: the current game, the on and off button, the latest lines and the time played](images/home.jpg)

*The screenshots on this page use demo data.*

## What you need

| | |
|---|---|
| System | Windows 10 version 2004 or newer, or Windows 11, 64-bit |
| Disk space | About 1 GB, or 1.8 GB with the NVIDIA part |
| Graphics card | Optional. An NVIDIA card can both read and translate. Other cards read the text while the processor translates |

You don't need Python or administrator rights. AQRIO was developed and tested on a Ryzen 7 6800H laptop with a GeForce RTX 3050 (4 GB).

## Install

1. Download `AQRIO-2.2.0-setup.exe` from the [latest release](https://github.com/nStress/AQRIO/releases/latest).
2. Run it. The installer isn't digitally signed, so Windows SmartScreen may show a warning. To continue, choose **More info**, then **Run anyway**.
3. If you have an NVIDIA card, leave the NVIDIA option on. It moves the translation from the processor to the card.

To check the download first, compare its SHA-256 fingerprint with the one in the release notes:

```powershell
Get-FileHash .\AQRIO-2.2.0-setup.exe
```

To update, install the new version over the old one. Your settings, glossaries and language packs stay.

## Start translating

1. Open AQRIO from the Start menu.
2. Turn on subtitles in the game.
3. In GeForce NOW, translation starts by itself when the game is in front. For any other game, bring its window to the front and press `Ctrl+Alt+J`.

If nothing appears over a game in exclusive full screen, switch the game to borderless window.

| Keys | Action |
|---|---|
| `Ctrl+Alt+T` | Turn the translation on or off |
| `Ctrl+Alt+O` | Show the original text, then return to the translation |
| `Ctrl+Alt+M` | Switch between dialogue and everything |
| `Ctrl+Alt+P` | Open the AQRIO window |
| `Ctrl+Alt+J` | Translate the window in front |

You can change the keys in **Settings**, under **Hotkeys**.

## Languages

English to Romanian is included. For any other pair, open **Languages** and press **Download**. Translation packs are 360 to 413 MB each, and the new language starts working when the download ends, without a restart.

![The Languages page with the list of offline packs](images/languages.jpg)

- **Reads:** Chinese, Czech, Danish, English, French, German, Greek, Hungarian, Icelandic, Indonesian, Italian, Japanese, Korean, Latvian, Polish, Portuguese, Romanian, Russian, Spanish, Swedish, Thai, Turkish, Ukrainian, Vietnamese.
- **Translates into:** all of the above, plus Arabic, Bengali, Hebrew, Hindi, Persian and Urdu.

A pair without English, such as Japanese to Italian, goes through English and needs two packs. AQRIO asks for both.

English to Romanian is the most polished pair, with extra rules for grammar, expressions and names from specific games.

## Make it yours

**Subtitles** changes the size, color, edge and background of the text, and how the original is erased. You see the result on a frame from your game before you go back to playing.

![The Subtitles page, with a line you drag to compare the original with the translation](images/subtitles.jpg)

**Glossary** decides how each name and term appears, per game. **History** keeps every translated line for 90 days, or for as long as you choose, so you can search, correct and export them.

![The History page with translated lines, filters and saving options](images/history.jpg)

**Settings** has five groups and a search box that takes you to any setting. Choose the background scene and the accent color, and decide what Home shows.

![The Appearance settings, with the background scenes, their brightness and the accent color](images/settings.jpg)

**Games** finds what you have installed from Steam, Epic Games, GOG, Ubisoft Connect, EA, Battle.net and Xbox. It only reads files on your PC and never signs in to your accounts. Games that aren't in the list work too.

## Online services

You can connect your own API key for Google Cloud Translation, DeepL, Microsoft Translator, Google Gemini, OpenAI or Claude. The service charges you at its own rates. While a service is on, it translates everything and the offline translator stays off. Home shows how many words you have sent this month, day by day. If the service doesn't answer, the line stays in the game's language and AQRIO asks again when it works.

![The words sent to an online service in the last 14 days, each day a planet that grows with them](images/words.jpg)

## Privacy

- **By default, no game text leaves your PC.** Screenshots never leave it, whatever you turn on.
- **With an online service on,** the lines AQRIO translates go to that service: dialogue only, or menus too if you translate everything. The AI services also get the previous line, the matching glossary terms and the name of the game.
- **Game pictures** come from the Steam store. For those, AQRIO sends Steam the name or number of the game. You can turn this off in **Settings**.
- **Language packs** are downloaded from Hugging Face when you ask for them.
- **API keys** are encrypted by Windows for your user account.

The full details are in the [privacy policy](PRIVACY.md).

## Good to know

- The translation is automatic and makes mistakes, mostly with words that have several meanings and with a character's gender. The glossary helps.
- The original line stays visible for a moment, until its translation is ready.
- Over detailed or moving backgrounds, you may notice a slight blur where the old text was.
- Voices stay in the game's language.
- The translation doesn't show up in screenshots or recordings. AQRIO hides it from them so that it doesn't read its own text.
- AQRIO doesn't modify games, but it does draw over them. If an online game forbids overlays, turn AQRIO off there.

## If something goes wrong

| What you see | What to do |
|---|---|
| "Waiting…" | Only the GeForce NOW launcher is open. Start a game |
| "Paused…" | Click inside the game |
| "Needs a pack" | Download the language pack with the button on the Home page |
| Traces of the old text | In **Subtitles**, under **Erasing**, widen the erased margin or erase the whole line |
| Text that is hard to read | In **Subtitles**, add a backdrop or an outline |

For anything else, [open an issue](https://github.com/nStress/AQRIO/issues) and say which game and which AQRIO version you use.

## Credits

AQRIO uses PP-OCR by PaddleOCR (Apache 2.0) to read text, and models by [Helsinki-NLP](https://huggingface.co/Helsinki-NLP/opus-mt-tc-big-en-ro) and [quickmt](https://huggingface.co/quickmt) (CC BY 4.0) to translate it. The full list of components and licenses is in [THIRD-PARTY.md](THIRD-PARTY.md) and in the `licenses` folder of the installed program.

This repository holds the installer and its documentation, not the source code.

AQRIO is an independent project. It isn't affiliated with NVIDIA, Valve or any game publisher. Game names and trademarks belong to their owners.
