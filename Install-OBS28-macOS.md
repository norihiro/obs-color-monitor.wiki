# Introduction
This page describes the install procedure step-by-step.

# Contents
- [GUI installation from PKG](#gui-installation-from-pkg-package)
- [GUI installation from ZIP](#gui-installation-from-zip-package)
- ~~CUI installation from ZIP for all users~~ This scheme is removed from OBS 28.0.
- [CUI installation from ZIP for current user](#terminal-installation-from-zip-package)

# GUI installation from package

1. Download and open the pkg file.
1. Follow the instruction.

# GUI installation from ZIP package

1. Download and open the zip package on a Finder.
   Once you open the file, a folder named `obs-color-monitor.plugin` will be created.
1. Open a new Finder window by clicking menu items `File` and `New Finder Window` in the top menu bar.
1. Go to home `Library` directory by holding `Option` key and clicking menu items `Go` and `Library` in the top menu bar.
1. Open Application Support`.
1. Open `obs-studio`.
1. Open `plugins`, or create a directory `plugins` and open `plugins`.
1. Drag and drop `obs-color-monitor.plugin` in the 1st window into `plugins`.

# Terminal installation from ZIP package
Type these commands on Terminal.
```
mkdir -p ~/Library/Application\ Support/obs-studio/plugins
cd ~/Library/Application\ Support/obs-studio/plugins
unzip ~/Downloads/obs-color-monitor-0.1.5-macos.zip
```
