# Web2AE privacy policy

Updated 20 December 2026 for Web2AE 1.4.1.

Web2AE is a local browser and After Effects tool by Elliot McKenzie / Zura.

## What the extension reads

Opening the popup displays the active page title and address and checks the local companion. Pressing **Send Current Page to AE** reads the active tab's page structure, visible text, element positions, styles, image pixels, title, address and a screenshot of the visible viewport. A screenshot can include sensitive information. Check the page before sending.

## Where the data goes

Web2AE transfers the capture to the After Effects companion on your computer at `127.0.0.1:17321` to build the requested composition. Web2AE does not send captures to the developer, analytics providers or a cloud service. It does not sell personal data or use it for advertising or profiling.

## Storage

The extension does not retain a browsing history. The companion keeps the latest capture in memory and saves local project assets in `%LOCALAPPDATA%\Web2AE\Captures` when you build. Assets can include the screenshot, text, page title, scene data and image crops. They remain until you remove them. Use **Working Files** to locate the folder. Deleting linked images can break projects. Collect your project files first.

Links to Zura’s website, YouTube and Instagram open only when you choose them. Web2AE does not send your capture to those sites.

## Permissions

- **activeTab** gives temporary access to the selected page when you invoke the extension.
- **scripting** runs the packaged collector in that tab.
- **Localhost** allows the extension to check the companion and send captures over the loopback connection.

Web2AE 1.4 and later no longer request the optional Chrome debugger permission used by previous versions.

## Contact

[Contact Zura](https://zuravfx.com/contact/) for privacy questions. Please do not include private browsing data in public bug reports.
