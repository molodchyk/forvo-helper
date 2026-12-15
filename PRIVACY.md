# Forvo Helper privacy policy

This policy covers Forvo Helper 1.0.1 for Chrome, Firefox and Opera. You can check the settings that apply to your installation in Options under Lookup.

## Recording and counts

On Forvo recording pages, the extension reads the current word, the page address and the recording controls. It can activate Forvo’s record button when you hover over it or press the shortcut. Forvo handles microphone access, the recording and any audio you submit. Forvo Helper does not request microphone access, record audio or send an audio copy to the developer.

The extension counts the submission buttons you use. This count can differ from the number of pronunciations Forvo publishes. The calendar and toolbar use a rolling 400-day history of words, original and normalized Forvo page addresses, local dates, first and last submission times and attempt counts. You can clear the recording history in Options under Stats without resetting your settings. This does not remove recordings on Forvo.

Refreshing the profile total may open an inactive tab for your Forvo account or public profile. The extension stores the username, profile address, count, refresh time and any short error message in your browser profile.

## Dictionary and chat options

For some Ukrainian words, the extension can mark stress locally. The following settings can also open third-party pages in your browser.

- **Dictionary lookup** sends the word to [Goroh](https://goroh.pp.ua/) in a search request and reads the result to find a stress mark.
- **Preload ChatGPT** opens the configured chat page when a Forvo recording page opens. Preloading alone does not include the word.
- **ChatGPT fallback** can fill a prompt containing the word and your prompt template when a stress mark is missing. [ChatGPT](https://chatgpt.com/) can read the filled text even before you press Send. Automatic submission is a separate option and is off by default. To avoid duplicates, the extension can check the latest visible message you sent in that chat.

Those visits can appear in browser history and use your existing sign-ins and cookies. Each service handles requests under its own policy. Turning off lookups prevents future lookups. It cannot remove a request or message already received by another service.

## Differences between browsers

**Chrome** enables automatic Goroh lookup, ChatGPT preload and fallback on a new installation. Disable them in Lookup if you do not want those visits. Chrome requests access to Forvo, Goroh and the supported ChatGPT domains at installation, along with the tabs permission to find and reuse tabs. Settings use Chrome sync storage. If you use browser sync, settings including your chat address and prompt template may be copied to other devices. The pending prompt uses local storage.

**Firefox and Opera** start with external lookups, preload, fallback and automatic submission off. They request access to the relevant provider when you enable an option. Firefox can also ask for permission to send the applicable data. You can disable the option or revoke site access in the browser. These editions do not request the general tabs permission. Settings are local to the browser profile. Pending prompts and temporary lookup tab identifiers use browser session storage. A pending prompt older than a minute cannot trigger a fill.

All editions keep workflow status locally, including the last detected word, page addresses, the most recent lookup result, source and a short sample when available. They use storage for preferences and history, alarms for the daily toolbar counter and scripting to run the included helpers on supported pages. The extension does not download executable code or sell your data. It does not use your information for credit decisions, advertising, tracking, analytics or unrelated purposes.

## Optional feedback after removal

The Chrome edition registers an [optional feedback form](https://molodchyk.com/extensions/uninstall/). If Chrome opens that page after removal, the website receives a page request with the product, browser source, extension version and interface language in the address. If you submit the form, Formspree receives those details, the reason you select and any comments or reply address you enter. You can close the page without submitting anything. The Firefox and Opera editions do not register this form.
