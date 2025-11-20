[WIP]

# Features controlled by Shields

[Brave Shields](https://brave.com/shields/) is Brave's primary layer of privacy protection against websites. 

## On Desktop

The Shields toggle controls the following privacy features on Desktop:

| Feature | Description | Toggleable per-site? | Toggleable globally? |
|----------|-------------|-------------|-------------|
| `Ad & tracker blocking` | Blocks ads & trackers. `Aggressive` mode blocks first-party ads & trackers in addition to third-party | Yes | Yes |
| `Upgrade connections to HTTPS` | Upgrades connections to HTTPS. `Strict` mode shows interstitial if upgrade fails | Yes | Yes |
| `Block scripts` | Block JavaScript from executing on the page. Selectively allow executing them| Yes | Yes |
| `Block fingerprinting` | Applies fingerprinting protections on a page, see [more details](https://github.com/brave/brave-browser/wiki/Fingerprinting-Protections)| Yes (can also toggle individual API protections) | Yes |
| `Block cookies` | Control third-party cookie blocking | Yes | Yes |
| `Forget me when I close this site` | Clears all storage set by a site when last tab for a site is closed, see [more details](https://brave.com/privacy-updates/25-forgetful-browsing/)| Yes | Yes |
| `Referrer stripping` | Cap referrer headers, see [more details](https://brave.com/privacy-updates/5-grab-bag/#2referrer-policy-changes) | No, but controllable via `Block cookies` | No, but controllable via `Block cookies` |
| `Query parameter stripping` | Remove query string parameters commonly used for tracking, see [more details](https://github.com/brave/brave-browser/wiki/Query-String-Filter) | No | No |


## Features NOT controlled by Shields (but should be)

- `Global Privacy Control (GPC)`: see how to [disable](https://support.brave.com/hc/en-us/articles/360017989132-How-do-I-change-my-Privacy-Settings#h_01HHFRRT6B5YTRREA4ZDARGTWM)
- `De-AMP`: controllable globally via `Settings` > `Privacy and security`
- `Auto-redirect tracking URLs` (or debouncing): controllable globally via `Settings` > `Privacy and security`
- `Reduce language fingerprinting`: controllable globally via `Settings` > `Privacy and security`. See [more details](https://brave.com/privacy-updates/17-language-fingerprinting/).
- `Client hints`: not controllable yet but should be.
- `Auto Shred`: not controllable yet but should be.
- `window.name` clearing

## Features NOT controlled by Shields (and cannot be) 

- [Everything](https://github.com/brave/brave-browser/wiki/Deviations-from-Chromium-(features-we-disable-or-remove)#services--features-we-disable-entirely) we use Chromium flags to disable, since these are global and require a browser restart.