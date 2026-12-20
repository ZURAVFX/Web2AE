# Web2AE 1.4.0 user guide

## Set up

[Download the Windows companion](https://github.com/ZURAVFX/Web2AE/releases/download/v1.4.0/Web2AE-v1.4.0-AE-Companion-Windows.zip). Close After Effects, extract the ZIP and run **Install Web2AE.bat**. If prompted, read the notice about enabling unsigned CEP panels. Restart After Effects and open **Window › Extensions › Web2AE**.

Install the [Chrome extension](https://chromewebstore.google.com/detail/web2ae-%E2%80%94-live-web-to-afte/apfelhnjcinfnjmddlfnikepkddpdllk) or see the [manual Chrome](../README.md#manual-chrome-install) and [Firefox](../README.md#firefox) options. Update the companion before the extension.

## Send a page

Open a website, scroll to the desired viewport and let its fonts and media load. Close any overlays first if you need to animate the underlying page. Leave the AE panel open and choose **Send Current Page to AE** in the browser extension. Keep that tab active and still until the transfer finishes.

## Choose your import settings

- **Build automatically** creates a composition when a capture arrives. Disable it to inspect the layer counts before choosing **Build Latest Capture**.
- **Create editable text layers** keeps matching text editable. For missing fonts and difficult text, the default preserves browser pixels and creates hidden editable copies. Turn off the TEXT PIXEL layer and enable EDITABLE FALLBACK to use one. Show shy layers if necessary.
- **Show substitute fonts** makes editable substitutes visible where possible. Check spacing and font weight. For the closest match, install the original font locally and rebuild.
- **Precomp semantic page sections** groups adjacent related layers while preserving their order.
- **Keep hidden browser screenshot** includes a locked guide above the composition. Unlock and toggle it to compare the result. It is excluded from the render.
- Set the duration and frame rate before building. Rebuild the same capture to compare settings in a new composition.

## YouTube and other app layouts

Videos are captured as still frames. A channel page can include separate thumbnails, a banner, headings and interface elements. With an open modal, the page behind it may be captured as dimmed image regions. Dismiss the dialogue first to work with its background. Some browser effects, fonts, shadows, clipping and overlapping elements may differ.

## Keep your assets

The **Working Files** button opens the linked capture folder. Keep it while any project uses it. Before moving a project, choose **File › Dependencies › Collect Files**.

[Privacy](PRIVACY.md) · [Troubleshooting](TROUBLESHOOTING.md)
