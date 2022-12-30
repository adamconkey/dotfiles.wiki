# Linux Setup

## Writing Disk Image

I use [balenaEtcher](https://www.balena.io/etcher/) on MacOS to write a disk image to a USB flash drive.

## Install Software
### Install Chrome
```bash
cd ~/Downloads
wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo dpkg -i google-chrome-stable_current.amd64.deb
```

### `snap` Installs
```bash
sudo snap install slack spotify
sudo snap install emacs --classic
```

### `apt` Installs
```bash
sudo apt install \
    build-essential \
    curl \
    git \
    htop \
    texlive-full \
    tmux \
    xclip
```
### `exa` (pretty `ls`)
```bash
sudo add-apt-repository ppa:spvkgn/exa
sudo apt update
sudo apt install exa
```


### NVIDIA Driver
1. Enter your GPU information [here](https://www.nvidia.com/download/index.aspx) to figure out which run file to download.
2. `sudo apt purge nvidia*` if there were any drivers already installed on the machine.
3. Reboot machine and enter TTY terminal with <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>F2</kbd>
4. Run the script:
    ```bash
    cd ~/Downloads
    sudo chmod +x NVIDIA-Linux-x86_64-525.60.11.run  # Whatever your file is named
    sudo ./NVIDIA-Linux-x86_64-525.60.11.run
    ```
5. Follow the prompts until it succeeds, and reboot.

## SSH Keys
1. Do `ssh-keygen` and follow prompts, use defaults.
2. Copy public key to clipboard: `xclip -sel c < ~/.ssh/id_rsa.pub`
3. Add the key where you need it, e.g. GitHub