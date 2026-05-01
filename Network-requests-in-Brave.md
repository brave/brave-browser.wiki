Brave, like all widely-used browsers, needs to make network requests in order to fetch security and browser updates. The Brave browser must also fetch the latest tracker and adblocking lists and resources that are required for Brave Shields, make [usage pings](https://github.com/brave/brave-browser/wiki/Brave%E2%80%99s-Capture-of-Usage-Data) unless the user opts out via settings, etc.

We have [network tests](https://github.com/brave/brave-core/blob/master/browser/net/brave_network_audit_allowed_lists.h) to ensure that the browser is not making unnecessary and privacy-harmful network requests and connections on start-up. We [proactively investigate](https://github.com/brave/brave-browser/issues/38058#issuecomment-2128256480) and stub out network requests, [especially to Google](https://github.com/brave/brave-browser/wiki/Deviations-from-Chromium-(features-we-disable-or-remove)#services-we-proxy-through-brave-servers).

The following requests are expected by default without the user opting into any Brave optional features:
| Endpoint | Description |
|----------|-------------|
| `star-randsrv.bsg.brave.com` | used for [STAR](https://brave.com/privacy-updates/19-star/), our privacy-preserving telemetry system |
| `go-updater.brave.com` | hosts manifests for Brave components including tracker & adblocker lists; the components are then downloaded from `brave-core-ext.s3.brave.com`. Chrome components needed in Brave as well also hit this endpoint first. See the [repo](https://github.com/brave/go-update) for additional details |
| `brave-core-ext.s3.brave.com` | hosts Brave's components, including frequently-updated tracker and adblocker lists |
| `variations.brave.com` | used for [Griffin](https://github.com/brave/brave-variations/) to manage feature roll outs |
| `usage-ping.brave.com` | used for [usage pings](https://github.com/brave/brave-browser/wiki/Brave%E2%80%99s-Capture-of-Usage-Data) |
| `componentupdater.brave.com` | Chrome components which are needed in Brave too such as the list of revoked TLS certificates, proxies `update.googleapis.com` so that we hide users' IP addresses from Google while fetching components |
| `redirector.brave.com` | proxies requests to Google, see [commit](https://github.com/brave/brave-core/commit/d27c92c77ac072ca2ad1ac056101ac00ab84e4c4) |
| `updates.bravesoftware.com` | browser updates, done via [Omaha/Sparkle](https://github.com/brave/brave-browser/wiki/Brave-omaha) |
| `extensionupdater.brave.com` | a holdover we no longer need, not used; see [Issue 32296](https://github.com/brave/brave-browser/issues/32296) |
| `safebrowsing.brave.com`, `safebrowsing2.brave.com` and `sb-ssl.brave.com` | see our documentation on how we protect users via [Safe Browsing](https://support.brave.com/hc/en-us/articles/15222663599629-Safe-Browsing-in-Brave) |
| `dict.brave.com` | proxy for a Google service (so we don't reveal the user's IP address to Google) which provides spellchecking dictionaries based on user locale |