Firstly, install the following dependencies:

| Distro | List of dependencies |
|---|---|
| Arch Linux | `git qt6-base xorg noto-fonts-emoji polkit ttf-opensans make alsa-utils kwindowsystem python3 xcompmgr`|
| Debian 11+ / Ubuntu 22.04+ | `git g++ qt6-base-dev fonts-noto-color-emoji make alsa-utils libkf5windowsystem-dev python3 xorg xcompmgr libxkbcommon-x11-dev` |

After installing dependencies run

```sh
sh -c "$(curl -fsSL plainde.org/install)"
```

or run this as root

```sh
sh -c "$(curl -fsSL plainde.org/installAsRoot)"
```

This script will install all plainDE components (plainPanel, plainControlCenter, plainAbout)