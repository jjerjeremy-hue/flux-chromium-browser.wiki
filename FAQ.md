# FAQ

## Is Flux available for free?

The published GitHub release downloads and Android preview are free to download. Desktop releases come from the repository's Releases page.

## Where can I download Flux?

Use [[Downloads]] or the [official GitHub Releases page](https://github.com/jjerjeremy-hue/flux-chromium-browser/releases). The current desktop version is 1.2.2. Android 1.0.1 is an early preview APK.

## Does Flux import saved passwords?

No. Chrome import supports bookmarks, browsing history, homepage preference, and search preference. It does not import saved passwords or website sign-ins.

## Is Flux on Google Play or the Apple App Store?

No. Flux has no listing on either store. The Android APK is installed manually from GitHub. The iPhone/iPad app is not currently available to download.

## Is the Android build production-ready?

No. Android 1.0.1 is an early preview signed with a debug certificate. It is not a production or Google Play release. See [[Android-Preview]] for installation and limitations.

## Is the macOS app signed?

The current macOS DMGs are unsigned preview packages. macOS may warn that the developer cannot be verified. Download them only from the official v1.2.2 release.

## Does Flux sync passwords?

Flux's documented Chrome import does not import saved passwords or website sign-ins. WebDAV sync is optional and uses a server you configure. The Android preview does not have cross-device profile sync.

## Why will a website not connect?

First test the same URL in another browser and confirm your device has internet access. Check VPN, proxy, firewall, DNS-filter, and captive-portal settings. If the problem affects only one site or only Flux, report the URL, Flux version, operating system, and steps to reproduce in [GitHub Issues](https://github.com/jjerjeremy-hue/flux-chromium-browser/issues/new). Do not post passwords, cookies, tokens, or private browsing data.

## Where do I report a bug or request a feature?

Open a [GitHub issue](https://github.com/jjerjeremy-hue/flux-chromium-browser/issues/new) and include the Flux version and operating system. Never include passwords, login codes, browser profile folders, or private sync credentials.
