# AQRIO privacy policy

Last updated: 31 December 2026

AQRIO reads the text of the game on your screen and draws a translation over it. This page says what it reads, what it keeps, what leaves your PC and how you stay in control.

The short version: reading and translating happen on your PC. AQRIO has no account, no ads, no analytics and no server of its own. The developer doesn't receive any of your data.

## What AQRIO reads

- **The game window.** While translation is on, AQRIO captures the window of the game you chose, or of GeForce NOW, to find the text in it. If you ask it to translate the window in front, it captures that window.
- **Your installed games.** It reads the lists that game launchers keep on your PC, to show your games. It doesn't sign in to any account.
- **Your hardware.** It reads the names and the load of your processor and graphics cards, to choose where to run and to draw the Performance page.

AQRIO doesn't record sound, your keystrokes or your location. It only reacts to its own keyboard shortcuts.

## What AQRIO keeps on your PC

- Your settings, glossaries and corrections.
- The lines it translated, with the time, the game and the speed. They are kept for 90 days unless you choose another period or turn this off.
- Translations it can reuse, so that a repeated line appears at once.
- For each game, a few pictures of its screen, used for the previews in the AQRIO window.
- A technical log, for finding problems.
- API keys, if you add any. Windows encrypts them for your user account.
- How many words, characters and requests went to each online translation service each day.

AQRIO uploads none of this. The one exception is what an online translation service needs, if you turn one on; the next section lists it.

## What leaves your PC

| When | What is sent | To whom |
|---|---|---|
| Game pictures are on (the default) | The Steam number of each game shown in AQRIO or, if it has none, its name | Valve (Steam) |
| You download a language pack | A request for the files of that pack | Hugging Face |
| You turn on an online translation service | See below | The service you chose |
| You press Report a problem or Privacy policy | Your browser opens a GitHub page | GitHub |

As with any internet connection, these companies also see your IP address.

**Online translation services are off until you add your own API key and pick one.** The choices are Google Cloud Translation, DeepL, Microsoft Translator, Google Gemini, OpenAI and Claude. AQRIO then sends the text it has to translate and your key, straight to that service. Some services get more, for a better translation:

- DeepL also gets the previous line.
- Gemini, OpenAI and Claude also get the previous line with its translation, the matching terms from your glossary and the name of the game.

If you translate dialogue only, menus and other text on screen aren't sent. If you translate everything, they are sent too. Pictures of your screen are never sent. Each service handles what it receives under its own privacy policy.

- [Google](https://policies.google.com/privacy)
- [DeepL](https://www.deepl.com/privacy)
- [Microsoft](https://privacy.microsoft.com/privacystatement)
- [OpenAI](https://openai.com/policies/privacy-policy/)
- [Anthropic (Claude)](https://www.anthropic.com/legal/privacy)
- [Valve](https://store.steampowered.com/privacy_agreement/)
- [Hugging Face](https://huggingface.co/privacy)
- [GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)

## Your choices

- **Turn off game pictures:** Settings, General, Get game art from Steam.
- **Turn off the history or change how long it is kept:** Settings, General, History and privacy.
- **Delete translated lines:** History, Clear.
- **Stop using an online service or remove its key:** Languages, Online services.
- **See or copy everything AQRIO keeps:** Settings, General, Open the data folder.
- **Delete everything:** if you installed AQRIO from the Microsoft Store, Windows removes its data when you uninstall it. The other installer asks you whether to delete the data.

## Children

AQRIO isn't directed at children and doesn't knowingly collect information about anyone.

## Changes and contact

If this policy changes, the new version appears on this page with a new date. For questions or requests, [open an issue on GitHub](https://github.com/nStress/AQRIO/issues). Issues are public, so don't include personal information.
