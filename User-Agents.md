## User Agents used by Brave clients

Brave uses various [User-Agent](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/User-Agent) request headers and user agent client hints ([Sec-CH-UA](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Sec-CH-UA)) on various platforms. The exact values vary depending on what version of the browser you're using and your OS architecture. Also see [how to detect Brave (for websites)](https://github.com/brave/brave-browser/wiki/Detecting-Brave-(for-Websites)).

### User Agent by Platform

| Platform | User-Agent | Sec-CH-UA | Notes |
|----------|-------------|-------------|-------------|
| MacOS (Desktop) | `Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/137.0.0.0 Safari/537.36` | `"Brave";v="137", "Chromium";v="137", "Not/A)Brand";v="24"` | We don't include `Brave` in the Sec-CH-UA header sent to websites that discriminate against Brave users, see [here](https://github.com/brave/brave-browser/wiki/Detecting-Brave-(for-Websites)) |
| Linux (Desktop) | `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/136.0.0.0 Safari/537.36` | `"Chromium";v="136", "Brave";v="136", "Not.A/Brand";v="99"` | We don't include `Brave` in the Sec-CH-UA header sent to websites that discriminate against Brave users, see [here](https://github.com/brave/brave-browser/wiki/Detecting-Brave-(for-Websites)) |
| Windows (Desktop) | `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/137.0.0.0 Safari/537.36` | `"Brave";v="137", "Chromium";v="137", "Not/A)Brand";v="24"` | We don't include `Brave` in the Sec-CH-UA header sent to websites that discriminate against Brave users, see [here](https://github.com/brave/brave-browser/wiki/Detecting-Brave-(for-Websites)) |
| Android (Mobile) | `Mozilla/5.0 (Linux; Android 10; K) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/137.0.0.0 Mobile Safari/537.36` | `"Brave";v="137", "Chromium";v="137", "Not/A)Brand";v="24"` | We don't include `Brave` in the Sec-CH-UA header sent to websites that discriminate against Brave users, see [here](https://github.com/brave/brave-browser/wiki/Detecting-Brave-(for-Websites)) |
| Android (`Request Desktop Site`) | `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/137.0.0.0 Safari/537.36` | `"Brave";v="137", "Chromium";v="137", "Not/A)Brand";v="24"` | We don't include `Brave` in the Sec-CH-UA header sent to websites that discriminate against Brave users, see [here](https://github.com/brave/brave-browser/wiki/Detecting-Brave-(for-Websites)) |
| iOS (Mobile) | `Mozilla/5.0 (iPhone; CPU iPhone OS 18_7 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/26.5 Mobile/15E148 Safari/604.1 Brave` | N/A | Client Hints are not available on iOS |
| iOS (`Request Desktop Site`) | `Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/26.5 Safari/605.1.15 Brave` | N/A | Client Hints are not available on iOS |



#### Notes

1. Brave on iOS switched from using Firefox's User Agent to Safari's User Agent in [2020](https://github.com/brave/brave-ios/pull/2309/files#diff-6cdeae7a8ef7c4d871ab68ef8eada1b83808494de0d557e72c56f209e783e9a2). As of version 1.78, Brave has started adding `Brave/1` in its User Agent on iOS.
2. Chromium applies [GREASE](https://source.chromium.org/chromium/chromium/src/+/main:components/embedder_support/user_agent_utils.cc;l=507-513) to Client Hints.