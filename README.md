# CrowdRig Desktop: checksums

CrowdRig Desktop puts CrowdRig into OBS for you. This page has the SHA-256 of every download, so you can check that the file on your computer is the one CrowdRig made.

Get the app from Setup in your CrowdRig console, or from [crowdrig.com](https://crowdrig.com). There are no downloads here.

## Check your file

Windows (PowerShell):

```
Get-FileHash CrowdRig-Desktop-Windows.zip
```

macOS:

```
shasum -a 256 CrowdRig-Desktop-macOS.zip
```

Linux:

```
sha256sum CrowdRig-Desktop-Linux.zip
```

The answer should match the line for your version below. Capital letters don't matter. If it differs, don't open the file: download it again, and write to hello@crowdrig.com if it still differs.

## 6.5.0

```
0e658a65c3f7d8d2ab6f7cdd7c900ec4cda6841b6ea5a126ba7a00dd17d7634f  CrowdRig-Desktop-Windows.zip
845b7f482e5de4bfd5d05a10b381be659ebe08f128d31ab962e33fc579472959  CrowdRig-Desktop-macOS.zip
5a6c7edfcbe59e5789be9d78180869c41dca3c36a70f4f4f8d2c937db54b1ceb  CrowdRig-Desktop-Linux.zip
```

© 2026 CrowdRig LLC
