# Windows Setup and Chrome Import

Flux for Windows is distributed as a portable ZIP package.

## Install Flux

1. Download the [Windows x64 ZIP for version 1.2.2](https://github.com/jjerjeremy-hue/flux-chromium-browser/releases/download/v1.2.2/Flux-Browser-1.2.2-x64.zip).
2. In File Explorer, open your Downloads folder and right-click the ZIP.
3. Choose **Extract All…**, then select a folder you can find again.
4. Open the extracted folder and double-click `Flux.exe`.
5. If Windows asks whether to allow the app to run, verify that you downloaded the ZIP from the official Flux GitHub release before continuing.

Flux is a portable ZIP build; this package does not use a traditional setup wizard. Keep the extracted folder together and create a shortcut to `Flux.exe` if you want one.

## Import Chrome data

When the first-run import option is offered, choose Chrome and select the data types you want to bring over. The supported import covers:

- Bookmarks
- Browsing history
- Homepage preference
- Search preference

Saved passwords and website sign-ins are not imported. You may need to sign in to websites again in Flux.

If Chrome is open, close it before importing if Flux cannot read its data. Keep Chrome installed and its profile available until the import finishes.

## Troubleshooting

- **Flux will not start:** extract the ZIP completely; do not try to run `Flux.exe` from inside the compressed folder.
- **Windows blocked the file:** confirm the source is the official v1.2.2 release before using Windows' file warning controls.
- **Import is empty:** confirm the correct Chrome profile is on this computer and Chrome is closed, then try again.
- **Sites do not load:** check that the computer is online and that a VPN, proxy, firewall, or DNS filter is not blocking the site. If only one site fails, test it in another browser too.

See [[Downloads]] for the current official packages.
