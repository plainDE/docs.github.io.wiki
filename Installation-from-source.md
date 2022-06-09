Firstly, install the following dependencies:

| Distro | List of dependencies |
|---|---|
| Arch Linux | `qt6-base xorg noto-fonts-emoji polkit ttf-opensans make alsa-utils kwindowsystem python3 xcompmgr`|
| Ubuntu 22.04+ | `g++ qt6-base-dev fonts-noto-color-emoji make alsa-utils libkf5windowsystem-dev python3 xorg xcompmgr libxkbcommon-x11-dev` |

Then download and run installation script:
```
curl -sL plainde.org/inst.sh | sh
```

This script will install all plainDE components (plainPanel, plainControlCenter, plainAbout)