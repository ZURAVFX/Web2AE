# Web2AE by Zura

[**Elliot McKenzie**](https://zuravfx.com/) · [YouTube](https://www.youtube.com/@zurasaur) · [Instagram](https://www.instagram.com/emvfx/) · [More tools](https://zuravfx.com/products/)

Turn the visible part of a webpage into After Effects layers. Animate headings, move images and edit shapes in your own composition. Web2AE runs locally on Windows 10 or 11 with After Effects 2024 or later.

[Product page](https://zuravfx.github.io/Web2AE/) · [Release notes](https://github.com/ZURAVFX/Web2AE/releases/tag/v1.4.1) · [Troubleshooting](docs/TROUBLESHOOTING.md)

## Install or update

1. **[Download the Windows companion](https://github.com/ZURAVFX/Web2AE/releases/download/v1.4.1/Web2AE-v1.4.1-AE-Companion-Windows.zip)**. Close After Effects, extract the ZIP and run **Install Web2AE.bat**. The installer backs up the previous Web2AE panel. If it asks to enable Adobe CEP development mode, review the prompt. This setting allows other unsigned CEP panels to load too.
2. Restart After Effects and leave **Window › Extensions › Web2AE** open.
3. **[Add Web2AE to Chrome](https://chromewebstore.google.com/detail/web2ae-%E2%80%94-live-web-to-afte/apfelhnjcinfnjmddlfnikepkddpdllk)**. If the store still has an older version, you can [install 1.4.1 manually](#manual-chrome-install).

Update the companion first. It can receive captures from earlier browser builds. The 1.4.1 extension needs the new companion.

## Capture a page

Scroll to the part you want to animate and let images and fonts finish loading. Close any consent dialogue first if you want the page behind it. Click Web2AE in your browser, choose **Send Current Page to AE** and keep the tab still until the transfer finishes.

The companion builds the composition in your open project. Videos appear as still frames. Complex browser effects may use image crops. The optional browser guide is hidden by default.

## What’s new in 1.4

- Web2AE preserves long text, measures individual lines and handles scrolled content more reliably.
- The panel can keep the browser appearance for missing fonts or show editable substitutes instead.
- Image isolation, rounded shapes, borders and section stacking have improved. Rebuilding a capture keeps the original scale.
- The extension stops a transfer if the tab or viewport changes. Chrome no longer needs debugger access.

## Firefox

[Download the temporary Firefox add-on](https://github.com/ZURAVFX/Web2AE/releases/download/v1.4.1/Web2AE-v1.4.1-Firefox-Temporary-Addon.zip) for Firefox 140 or later. Extract the ZIP, visit `about:debugging#/runtime/this-firefox` and choose **Load Temporary Add-on**. Select the extracted **manifest.json**. Firefox removes temporary add-ons when it restarts.

## Manual Chrome install

[Download the Chrome 1.4.1 ZIP](https://github.com/ZURAVFX/Web2AE/releases/download/v1.4.1/Web2AE-v1.4.1-Chrome.zip) and extract it into a folder you can keep. Disable the store copy to avoid duplicates. In `chrome://extensions`, enable **Developer mode**, choose **Load unpacked** and select the extracted folder. When you switch back to the store build, remove the unpacked copy first.

## Working files

Keep the linked images in `%LOCALAPPDATA%\Web2AE\Captures` while you use the project. Choose **File › Dependencies › Collect Files** in After Effects before moving it.

[User guide](docs/USER_GUIDE.md) · [Privacy policy](docs/PRIVACY.md) · [Report a problem](https://github.com/ZURAVFX/Web2AE/issues)

Copyright © 2026 Elliot McKenzie / Zura. All rights reserved.
