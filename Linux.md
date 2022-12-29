# Linux Setup

## Writing Disk Image

I use [balenaEtcher](https://www.balena.io/etcher/) on MacOS to write a disk image to a USB flash drive.

## Install Chrome
```bash
cd ~/Downloads
wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo dpkg -i google-chrome-stable_current.amd64.deb
```

## `snap` Installs
```bash
sudo snap install \
    slack \
    spotify
```

## `apt` Installs
```bash
sudo apt install \
    emacs \
    git \
    htop \
    tmux
```