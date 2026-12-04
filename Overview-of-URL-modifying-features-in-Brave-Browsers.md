# Overview of URL modifying features in Brave Browsers

_Updated Dec 4, 2026_

There are 3 different "URL cleaning" behaviors in Brave Browser:

- **[Query string filtering](https://github.com/brave/brave-browser/wiki/Query-String-Filter):** Automatically removes known user-identifying tracking parameters (click IDs, email tokens, etc.) from the query string before non-same-site `GET` requests, so they never reach the server, omnibox, or `Referer` header. Enabled as part of Shields. (The adblock `removeparam` filter option performs similar query-param removal and can also apply to same-site requests.)
- **[Tracker removal / debouncing](https://github.com/brave/brave-browser/wiki/Debouncing):** Rewrites cross-site "bounce tracker" redirect URLs into direct navigations to the final destination, so redirecting servers never get the chance to set cookies or log the click. Does not upgrade to HTTPS or strip params from the destination (those are handled by the other behaviors).
- **[Clean links (Copy clean link)](https://github.com/brave/brave-browser/wiki/Copy-clean-link):** When a link is copied or shared, removes attribution/clutter parameters (e.g. `utm_source=facebook`) using a manually-curated list. The result is also debounced and query-filtered, so it's at least as clean as visiting the URL in Brave. Primarily user-initiated, with an optional JS-clipboard-API path on safelisted sites.

## Where behavior applies

| Action | URL cleaning behavior | Notes / caveats |
| --- | --- | --- |
| Context menu → "Copy Link Address" | None | Raw URL copied as-is |
| Context menu → "Copy Clean Link" | Clean links | Desktop (right-click on link or address bar); also in Share and macOS app menu |
| Address bar → `Ctrl+C` / `Cmd+C` | Clean links | On by default except macOS; toggle via `brave://flags/#brave-copy-clean-link-by-default` |
| Share (share sheet / sharing hub) | Clean links | Desktop, Android, iOS; on mobile also via long-press on links |
| JS Clipboard API (page's own copy/share button) | Clean links (JS API) | Off by default; desktop only; only on safelisted sites (`clean-urls-permissions.json`); toggle via `brave://flags/#brave-clean-link-js-api`. Known gaps: cannot distinguish clipboard context, so a copied value that looks like a matching URL (e.g. a password) is also cleaned |
| Same-site top-level navigation | None (query filtering & debouncing do not apply) | `removeparam` adblock filters can still apply |
| Cross-site top-level navigation | Query string filtering + debouncing | Requires Shields |
| Same-site subresource load | None | `removeparam` adblock filters can still apply |
| Cross-site subresource load | Query string filtering | Requires Shields |
| Cross-site redirect | Query string filtering + debouncing | Requires Shields |

## Feature matrix

| Feature | Platforms | Rules | Navigation (same-site) | Navigation (cross-site) | Sub-resources (same-site) | Sub-resources (cross-site) |
| --- | --- | --- | --- | --- | --- | --- |
| URL clean copy | All | clean-urls.json | NA | NA | NA | NA |
| URL clean copy (JS API) | Desktop | clean-urls.json + clean-urls-permissions.json | NA | NA | NA | NA |
| Query param stripping | All | query_filter/browser/utils.cc | No | Yes | No | Yes |
| Debouncing | All | debounce.json | No | Yes | No | No |
| `removeparam` | All | various | Yes | Yes | Yes | Yes |
| HTTPS Upgrades | All | https-upgrade-exceptions-list.txt | Yes | Yes | Yes | Yes |