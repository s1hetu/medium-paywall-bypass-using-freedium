# Medium → Freedium Mirror Redirect

This Chrome extension automatically redirects Medium articles to a Freedium Mirror instance to bypass the paywall.

## How It Works

The extension uses a declarative net request rule to intercept requests to Medium URLs (`medium.com` and its subdomains) and redirects them to `freedium-mirror.cfd`.

Specifically, it transforms a URL like:
`https://medium.com/some-article`
to
`https://freedium-mirror.cfd/https://medium.com/some-article`

## Installation

1.  Download or clone this repository.
2.  Open Chrome and navigate to `chrome://extensions/`.
3.  Enable "Developer mode" in the top right corner.
4.  Click on "Load unpacked".
5.  Select the directory where you downloaded the extension.

The extension is now active. When you navigate to a Medium article, it will be automatically redirected.