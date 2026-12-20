# Web2AE troubleshooting

## The extension cannot connect

Install the [1.4.1 Windows companion](https://github.com/ZURAVFX/Web2AE/releases/download/v1.4.1/Web2AE-v1.4.1-AE-Companion-Windows.zip) and restart After Effects. Open **Window › Extensions › Web2AE**. Keep just one Web2AE panel running. The 1.4.1 browser extension needs an updated companion. Use **Restart Bridge** if another instance was holding port 17321.

## YouTube shows a dialogue

Web2AE captures what is visible. Resolve or dismiss the dialogue in your browser, then wait for the page to finish loading and send it again. Videos are still frames.

## The page looks different

Check that the correct fonts are installed. Disable **Show substitute fonts** to keep browser text crops where a font is missing. For complex graphics, Web2AE may use image crops containing the original background. Check the Activity log for skipped layers. Try a smaller window if you hit the layer or transfer limit.

## A build failed

Check the project for an incomplete import before retrying. Check free disk space and confirm the duration and frame rate are valid. If a project reports missing footage, open **Working Files** and check that the linked assets still exist.

## Restore the previous panel

Close After Effects. Run **Uninstall Web2AE.bat**, then copy the desired panel backup from `%LOCALAPPDATA%\Web2AE\Panel Backups` to `%APPDATA%\Adobe\CEP\extensions\Web2AE`. Use a matching browser build from [earlier releases](https://github.com/ZURAVFX/Web2AE/releases).

[Report a problem](https://github.com/ZURAVFX/Web2AE/issues) with your browser and AE versions. Remove private information from screenshots and logs before sharing.
