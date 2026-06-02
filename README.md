# Yappie Releases

Public release binaries + `latest.yml` for the Yappie Electron client.
This repo intentionally has no source — application code lives in the
private `yappie-client` repo.

`electron-updater` reads the GitHub Atom feed (`releases.atom`) on this
repo to discover new versions and downloads the matching `Yappie-Setup.exe`
+ `latest.yml` directly from the release assets.