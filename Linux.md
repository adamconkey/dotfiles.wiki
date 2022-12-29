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

## NVIDIA Driver
1. Enter your GPU information [here](https://www.nvidia.com/download/index.aspx) to figure out which run file to download.
2. `sudo apt purge nvidia*` if there were any drivers already installed on the machine.
3. Reboot machine and enter TTY terminal with <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>F2</kbd>
4. Run the script:
    ```bash
    cd ~/Downloads
    sudo ./NVIDIA-Linux-x86_64-525.60.11.run  # Whatever your file is named
    ```
5. Follow the prompts until it succeeds, and reboot.