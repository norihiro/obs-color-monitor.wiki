# Introduction
This page describes the install procedure step-by-step.

# Contents
- [GUI installation from DMG](#gui-installation-from-dmg-package)
- [GUI installation from ZIP](#gui-installation-from-zip-package-for-all-users)
- [CUI installation from ZIP for all users](#terminal-installation-from-zip-package-for-all-users)
- [CUI installation from ZIP for current user](#terminal-installation-from-zip-package-for-current-user-only)

# GUI installation from DMG package

1. Download and open the dmg package. A window with two icons will appear.
1. Drag and drop `obs-color-monitor` into `plugins` displayed the window.

Note that if you never installed other plugins, you need to create a directory `/Library/Application Support/obs-studio/plugins` before this step.

# GUI installation from ZIP package for all users

1. Download and open the zip package on a Finder.
   Once you open the file, a folder named `obs-color-monitor` will be created.
1. Open a new Finder window and go to `/Library/Application Support/obs-studio/plugins`.
   1. Type Command + Shift + G and input `/`.
   1. Then, enter `Library`, ..., `plugins`.
1. Copy the folder `obs-color-monitor` into `plugin`.

Once you copied `obs-color-monitor`, the directory structure will be as below.
<p align='center'><img width="33%" src='images/obs-plugin-dir.png'/></p>

# Terminal installation from ZIP package for all users
Type these commands on Terminal.
```
sudo mkdir -p '/Library/Application Support/obs-studio/plugins'
cd '/Library/Application Support/obs-studio/plugins'
sudo unzip ~/Downloads/obs-color-monitor-0.1.5-macos.zip
```

# Terminal installation from ZIP package for current user only
Type these commands on Terminal.
```
mkdir -p ~/Library/Application\ Support/obs-studio/plugins
cd ~/Library/Application\ Support/obs-studio/plugins
unzip ~/Downloads/obs-color-monitor-0.1.5-macos.zip
```
