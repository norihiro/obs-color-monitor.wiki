This page describes how to install the plugin on Fedora.

## Install from repository

We provide an RPM repository for DNF.
The repository contains plugins made by Norihiro for the [OBS Studio shipped by Fedora project](https://packages.fedoraproject.org/pkgs/obs-studio/).

Step 1: Add the repository to your system.
```sh
sudo dnf install https://www.nagater.net/rpm-for-obs/fedora/noris-plugins-for-obs.rpm
```

Step 2: Install the plugin
```sh
sudo dnf install obs-studio-plugin-color-monitor
```
