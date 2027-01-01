# Twitch Ad Blocker

A Tampermonkey userscript that blocks Twitch stream ads (prerolls and midrolls) and keeps the stream playing after ad breaks.

## Install

1. Install [Tampermonkey](https://www.tampermonkey.net/). In Chrome, turn on **Allow User Scripts** for it (Extensions → Tampermonkey → Details).
2. Install from [Greasy Fork](https://greasyfork.org/en/scripts/609267-twitch-ad-blocker), or open [twitch-adblocker.user.js](https://github.com/schnookiecakes/twitch-adblocker/raw/main/twitch-adblocker.user.js) and click **Install**.
3. Disable any other Twitch ad-block script. Only one should run.

## How it works

- Your stream is requested as an iPhone (`ios`) client instead of `web`. Since Twitch's December 2026 changes, `web` streams get prerolls and midrolls while `ios` streams come back without them, at full quality.
- If an ad break still reaches the stream, it switches to an ad-free source (usually 1080p, 360p if no full-quality source is ad-free).
- If Twitch puts the ad on every source, it plays the channel's own live recording until the ad is over, 15-30 seconds behind live, then returns to live without reloading the player. On channels that don't save their broadcasts, or limit them to subscribers, the ad is blanked instead.
- After the break it goes back to your normal quality on its own.
- A small "Blocking ads" banner shows at the top-left of the player while a break is being blocked.
- If the player stalls when a break ends, it reloads straight away instead of sitting frozen. Pauses you make yourself are left alone.

## Settings

Set these in the browser console on twitch.tv, then reload the page:

| Setting | Effect |
|---|---|
| `localStorage.setItem('twitchAdSolutions_preferLowQualityBackup', 'false')` | Pause during ads instead of dropping to 360p |
| `localStorage.setItem('twitchAdSolutions_liveRecordingBackup', 'false')` | Don't use the live recording; blank the ad when every source has it |
| `localStorage.setItem('twitchAdSolutions_earlyReleaseSkipReload', 'false')` | Always reload the player after a break |
| `localStorage.setItem('twitchAdSolutions_forcePlatform', 'off')` | Request the stream as `web` again (or `'android'` instead of the default `'ios'`) |
| `localStorage.setItem('twitchAdSolutions_backupTokensSignedOut', 'false')` | Request the ad-free backup streams signed in instead of signed out (signed out is the default since 1.1.0) |

To undo a setting, run `localStorage.removeItem('<setting name>')`.

## License

MIT, see [LICENSE](LICENSE). Includes code from TwitchAdSolutions (© TwitchAdSolutions Contributors).
