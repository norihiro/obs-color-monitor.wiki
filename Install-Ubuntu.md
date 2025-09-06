This page describes how to install the plugin on Ubuntu.

## Compile from the source

Step 1: Clone from git
This is the common step for everyone who wants to build from the source.
```sh
git clone https://github.com/norihiro/obs-color-monitor.git -b 0.9.3
cd obs-color-monitor
```
There are several options depending on how you want to install.

Step 2.A: Build and install for all users
```sh
cmake -S . -B build -DCMAKE_INSTALL_PREFIX=/usr -DLINUX_PORTABLE=OFF
cmake --build build
sudo cmake --install build
```

Step 2.B: Build a DEB package and install it
```sh
cmake -S . -B build -DCMAKE_INSTALL_PREFIX=/usr -DLINUX_PORTABLE=OFF
cmake --build build
(cd build && make package)
cp build/obs-color-monitor-0.9.3-linux-x86_64.deb /tmp
sudo apt install /tmp/obs-color-monitor-0.9.3-linux-x86_64.deb
```

Step 2.C: Build for current user
```sh
cd obs-color-monitor
cmake -S . -B build -DCMAKE_INSTALL_PREFIX=$HOME/.config/obs-studio -DLINUX_PORTABLE=ON
cmake --build build --parallel 4
cmake --install build

# I'm sorry, below is a workaround.
mkdir -p $HOME/.config/obs-studio/plugins/obs-color-monitor/{bin/64bit,data}
mv $HOME/.config/obs-studio/obs-plugins/64bit/obs-color-monitor.so $HOME/.config/obs-studio/plugins/obs-color-monitor/bin/64bit/
mv $HOME/.config/obs-studio/data/obs-plugins/obs-color-monitor/* $HOME/.config/obs-studio/plugins/obs-color-monitor/data/
```

## Use a PPA
Instead of building from the source, you may install from my PPA.
```sh
sudo add-apt-repository ppa:norihiro/plugins-for-obs-studio
sudo apt update
sudo apt install color-monitor-plugin-for-obs
```