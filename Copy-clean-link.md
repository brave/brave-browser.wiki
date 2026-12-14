**Note: this is a different feature from the [Query String Filter](https://github.com/brave/brave-browser/wiki/Query-String-Filter).**

# Copy clean link

The goal of the copy clean link feature is to remove anything that's not needed in the query string of a URL (typically attribution clutter like `utm_source=facebook`). This is achieved by removing the parameters present in a [manually-curated list](https://github.com/brave/adblock-lists/blob/master/brave-lists/clean-urls.json).

While the goal is different from the [privacy feature which removes query string trackers](https://github.com/brave/brave-browser/wiki/Query-String-Filter) automatically when Shields is enabled (link to wiki), a cleaned URL will also be [debounced](https://github.com/brave/brave-browser/wiki/Debouncing) and have its user trackers removed and so it will be at least as clean as what you would get as a result of visiting the URL in Brave.

## Implementation

[Implemented on desktop](https://github.com/brave/brave-browser/issues/23315) via right-click menu on the URL bar, Share, right-click on link. It is also [enabled by default for `Ctrl+C`](https://github.com/brave/brave-browser/issues/26761) [except on macOS](https://github.com/brave/brave-browser/issues/29303) due to focus problems on that platform. Support for the keyboard shortcut can be toggled via `brave://flags/#brave-copy-clean-link-by-default`.

On macOS, it's also in the [application menu](https://github.com/brave/brave-browser/issues/26825).

On iOS, it is available via [a long-press on links](https://github.com/brave/brave-ios/issues/6179) and the [share option](https://github.com/brave/brave-ios/issues/8070). The same is true on [Android](https://github.com/brave/brave-browser/issues/26013).

### Issue trackers

Engineering issues: https://github.com/brave/brave-browser/issues?q=is%3Aissue+label%3Acopy-clean-link+

List issues: https://github.com/brave/adblock-lists/issues?q=is%3Aissue+label%3A%22Clean+URLS%22

## Writing new filters

Anybody can suggest new additions to the list by [submitting a PR](https://github.com/brave/adblock-lists/compare).

### Basic requirements

- Include an example URL in the PR and/or commit message.
- The original and cleaned URLs must lead to the same page.
- Cannot break the page.
- Cannot change the page functionality (e.g. causing the page to be potentially shown in a different language by removing a language parameter).
- Only HTTP/HTTPS URLs can be targeted.

### Tips

- Avoid the global scope (`*://*/*`) for parameters that are too generic (i.e. likely to be used for different purposes on different sites).
- Avoid changing the last element of JSON arrays to make `git blame` easier. Add to the beginning instead.
- Keep the test entries last in the file.
- Look for the parameters in the [Adguard list](https://github.com/AdguardTeam/AdguardFilters/tree/master/TrackParamFilter/sections) to see whether any of them are commented-out in that list due to breakage.

# Copy clean link from JS (JS API permission)
In addition to the user-initiated actions above (right-click, Share, Ctrl+C), Brave can also clean URLs that a web page itself writes to the clipboard through the JavaScript clipboard API — for example when you click a site's own "Copy link" or "Share" button. In that case the user never interacts with Brave's menus, so the cleaning happens transparently as the page copies the link.

Because this lets page script trigger clipboard rewriting, it is gated behind an explicit, manually-curated safelist rather than applying everywhere. A page's URL must match an entry in the js_api permission list for its clipboard writes to be sanitized; on all other pages, JS clipboard writes are left untouched. When a page is permitted, the copied URL is cleaned using the exact same filters described in [Writing new filters](https://github.com/brave/brave-browser/wiki/Copy-clean-link/_edit#writing-new-filters) above.

The feature is disabled by default and can be toggled via brave://flags/#brave-clean-link-js-api (desktop only: Windows, Linux, and macOS).

## How it works
The page writes a URL to the clipboard via the JS clipboard API (typically a site's own copy/share button).
Brave checks whether the page's current URL matches the js_api permission list.
If it matches, the URL is run through the normal clean-link filters before landing in the clipboard; if nothing changes, the original text is kept as-is.
Note: cleaning is based solely on the page URL matching the permission, so a copied value that merely looks like a matching URL (e.g. a password) will also be cleaned — there is no way to distinguish the clipboard context.
Permission list format
Permissions live in clean-urls-permissions.json as a dictionary with a js_api array of URL patterns:


{
  "js_api": [
    "*://*.youtube.com/*"
  ]
}
Adding a new site
Anybody can suggest a new site by submitting a PR that adds a pattern to the js_api list, following the same workflow as the filters.

Only add a site whose own copy/share buttons produce URLs that the clean-link filters can meaningfully clean.
Include an example URL and the page that triggers the copy in the PR and/or commit message.
Prefer narrowly-scoped patterns over broad ones; avoid overly generic scopes.
The permission only enables cleaning — the actual parameters removed still come from the clean-link filter list, so make sure a matching filter exists (or add one).

# Web Share API

In addition to cleaning URLs that a page writes to the clipboard (see [Copy clean link from JS](#copy-clean-link-from-js-js-api-permission) above), Brave can also clean the URL a page passes to the [Web Share API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Share_API) via `navigator.share()`. Sites often use this for their own "Share" / "Share via…" buttons, which hand a page-supplied URL straight to the OS share sheet — the same kind of attribution-parameter exfiltration surface as a JS clipboard write.

Because the surface is the same, Web Share reuses the **exact same** clean-link JS policy as clipboard cleaning:

- Same feature flag: `brave://flags/#brave-clean-link-js-api` (disabled by default; desktop only: Windows, Linux, and macOS)
- Same `js_api` permission list in `clean-urls-permissions.json`
- Same clean-link filters described in [Writing new filters](#writing-new-filters)

If the page is not on the permission list, or the flag is off, the shared URL is left untouched.

## How it works

The page calls `navigator.share({ url: ... })` (typically a site's own share button). Brave checks whether the page's current URL matches the `js_api` permission list. If it matches, the shared URL is run through the normal clean-link filters **before** it is forwarded to the OS share sheet; if nothing changes, the original URL is kept as-is.

Cleaning is applied once at the start of the share operation so both the direct share path and the Safe Browsing–deferred path receive the sanitized URL. Upstream still validates the page-supplied URL; only the value handed to the platform share sheet is replaced.

Adding a site for Web Share uses the same `js_api` permission list and workflow as clipboard cleaning — there is no separate Web Share allowlist. Prefer narrowly scoped patterns, include an example shared URL and the page that triggers `navigator.share()` in the PR, and ensure a matching clean-link filter exists (or add one).

### Example

On a permitted site such as `x.com`, choosing **Share post via…** and then **Copy** from the native share sheet should yield a URL without tracking parameters such as `a`, `s`, and `t`.