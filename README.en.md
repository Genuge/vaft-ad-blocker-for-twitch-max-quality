[Français](README.md) | **English**

# vaft ad blocker for twitch max quality

Blocks video ads on Twitch while keeping the best possible picture quality during the ad.
Available as an extension (Chrome, Edge) and as a userscript (Tampermonkey).

Modified version of the **vaft** script from [TwitchAdSolutions](https://github.com/pixeltris/TwitchAdSolutions).
Unofficial project, not affiliated with Twitch.

## Install (easiest way)

**[Open the installation page](https://genuge.github.io/vaft-ad-blocker-for-twitch-max-quality/#en)**: 4 steps, about 3 minutes, with Tampermonkey.
Updates then install on their own.

## Install the extension (Chrome, Edge)

No Tampermonkey needed, but no automatic updates.

1. Click **Code > Download ZIP**, then extract the ZIP into a folder you will keep.
2. Open `chrome://extensions` or `edge://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and choose the `extension` folder.
4. Reload Twitch.

Don't run the extension and the userscript at the same time, or alongside another blocker made for Twitch.

## What changes compared to vaft 37.0.0

- Backup streams are requested without an account first, then with the account.
- They are checked in parallel and stay open during the ad.
- Segments are renumbered at each stream change, to keep the player from getting stuck.
- 360p is only used as a last resort.
- Automatic updates come from this repository.

## Known limitations

- If Twitch puts an ad in every stream at once, the picture waits for the first one to finish: about 15 s observed when opening a channel, 34 s in a simulation in the middle of a stream.
- The player reloads at the end of the ad (about 1 s of interruption).
- Twitch can make the script ineffective at any time.
- Firefox has not been tested.

## Data

The script uses the Twitch session already open in the browser to request streams from Twitch.
It sends nothing to any other service.

**When reporting a problem**, never copy the worker code shown in the console: it may contain your Twitch login token. The `Blocking ads (...)` lines are enough.

## Credits and license

- [pixeltris/TwitchAdSolutions](https://github.com/pixeltris/TwitchAdSolutions) (MIT, see `LICENSE-MIT-TwitchAdSolutions`)
- [cleanlock/VideoAdBlockForTwitch](https://github.com/cleanlock/VideoAdBlockForTwitch) (GPL-3.0)

This version is distributed under GPL-3.0, see `LICENSE`. Modified in December 2026.
