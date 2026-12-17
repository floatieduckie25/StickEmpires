# Stick Empires 2.37

Play the game at **https://floatieduckie25.github.io/StickEmpires/**.

The site uses [Ruffle](https://ruffle.rs/) to run the Flash game in a browser. The GitHub Actions workflow downloads the official version 2.37 SWF during publishing and places it beside the web page, so the large game file does not need to be committed to this repository.

## Publishing

The repository's GitHub Pages source must be set to **GitHub Actions** in **Settings → Pages**. New commits to `main` then build and publish the site automatically. The workflow can also be started manually from the Actions tab.

## Compatibility

Ruffle emulates Flash in a modern browser, but it does not provide the original game's server. Sign-in, multiplayer, or other online features may not work from a static GitHub Pages site.
