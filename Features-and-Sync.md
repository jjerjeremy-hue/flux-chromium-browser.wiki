# Features and Sync

## Desktop browser

Flux is built on Chromium and provides:

- Separate browser profiles for keeping browsing contexts apart.
- Bookmarks and browsing history.
- Chrome import for bookmarks, browsing history, homepage preference, and search preference. Passwords and website sign-ins are not imported.
- A configurable home and new-tab page.
- An optional ChatGPT side panel for using ChatGPT alongside a page.
- Optional WebDAV sync for supported profile data and settings.

## Profiles

Use separate profiles for different contexts, such as personal and work browsing. Profiles keep their browser data separate. Create and switch profiles in Flux's profile controls.

## WebDAV sync

WebDAV sync is optional. It requires a WebDAV server you control or are authorized to use, plus a reachable server URL and credentials if your server requires them. Configure sync in Flux's settings and choose which profile/data to sync.

Use a server you trust. Anyone with access to the configured WebDAV location may be able to access the synced browser data. Do not put credentials into public issues or screenshots. Sync depends on the server and network connection; it is not a Flux-hosted account service.

The Android preview does **not** currently implement cross-device profile sync. Mobile browsing data remains on that device.

## AI side panel

The desktop side panel opens ChatGPT alongside your current page. It is optional and uses ChatGPT's website; Flux does not claim to provide a separate AI model or API. Do not paste sensitive information into an AI service unless you intend to share it with that service.

See [[Windows-Setup-and-Import]] for Chrome import and [[FAQ]] for limitations.
