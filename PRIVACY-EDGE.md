# Forvo Helper privacy in Microsoft Edge

This notice applies to version 1.0.1 built specifically for Microsoft Edge.

## Recording and counts

On supported Forvo recording pages, the extension reads the current word, address and recording controls. Your shortcut or hover setting can trigger Forvo’s record button. Forvo handles microphone permission, audio and the recordings you choose to submit. The extension does not request the microphone or make its own copy of audio.

The toolbar and calendar count recording submissions in this profile. A rolling 400-day history can include words, original and normalized Forvo addresses, local dates, submission times and attempt counts. The count can differ from the published total. The extension can open an inactive Forvo account or public profile tab to refresh that total. The username, profile address, count, refresh time and any short error can be stored locally.

## Optional lookups

A simple Ukrainian stress mark can be calculated locally for a word with one vowel. External lookups are off by default. If you enable a provider, the extension asks Edge for the relevant site permission.

- Goroh can receive the word in a dictionary request.
- Preloading ChatGPT opens the selected page without a word. When the dictionary gives no stress mark, the optional fallback can fill the selected chat with a prompt containing the word. The site can read the draft immediately. Automatic submission requires a separate choice. A duplicate check can read the most recent visible user message.

These visits may appear in browser history and use existing sign-ins and cookies. Each provider handles requests under its own policy.

## Retention and control

Settings, the latest word and page addresses, lookup result and a short sample can remain locally in your Edge profile. Settings can include a chat address and prompt template. Pending prompts and temporary tab details use session storage. A pending prompt older than one minute cannot trigger a new fill.

Use **Options → Lookup** to disable the providers, or withdraw site permissions in Edge. Clear recording history under **Options → Stats**. Clearing that history leaves recordings on Forvo intact. Disabling lookups cannot withdraw a request or message already received by another service.

This edition has no developer analytics, ads, settings sync or removal survey. The developer does not receive or sell your words, recordings or prompt history through the extension.

## Questions

Keep private information out of public reports. For general questions, use the [project issue tracker](https://github.com/molodchyk/forvo-helper/issues).
