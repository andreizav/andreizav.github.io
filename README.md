# andreizav.github.io

- `lpg/` is the link page of the Android app [Israel LPG Finder](https://github.com/andreizav/Israel-LPG-Finder). If the app is installed, Android opens it instead of this page.
- `.well-known/assetlinks.json` lets Android do that. It must stay at the root of the site. First fingerprint: the Google Play signing key; second: the upload key, for builds installed by hand.
- `.nojekyll` is needed: without it GitHub Pages does not publish `.well-known`.
