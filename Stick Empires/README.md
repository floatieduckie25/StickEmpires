# Stick Empires 2.37 — GitHub Pages package

This folder contains a simple browser page for the supplied stickempires2.37.swf file. It uses the Ruffle Flash emulator loaded from the official CDN.

## Publish with GitHub Pages

1. Extract this ZIP.
2. Create a GitHub repository and upload the **contents** of this folder so index.html is at the repository root. Uploading only the ZIP will not publish the site.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select main and /(root), then save.
5. Open the Pages URL GitHub shows after deployment.

The page needs internet access to load Ruffle from its CDN.

## Compatibility note

The SWF contains SmartFoxServer code. Ruffle’s web version cannot make arbitrary TCP/XMLSocket connections directly in a browser; that requires a separate WebSocket proxy. GitHub Pages serves static files and does not run that proxy or the game server, so the title/login screen may appear while sign-in or online matches fail. This ZIP does not include a server or proxy.

## Game file and rights

The SWF was supplied by the person who requested this package. Stick Empires and its art, code, and other game content remain the property of their respective rights holders. This ZIP does not grant redistribution rights. Before putting the SWF in a public repository, make sure you have permission; otherwise keep the repository private or remove the SWF and add a copy you are authorized to host.

## References

- [Stick Empires download page](https://www.stickempires.com/tutorial.php)
- [Ruffle website package downloads](https://ruffle.rs/downloads.html)
- [Ruffle FAQ: browser socket connections](https://github-wiki-see.page/m/ruffle-rs/ruffle/wiki/Frequently-Asked-Questions-For-Users)
