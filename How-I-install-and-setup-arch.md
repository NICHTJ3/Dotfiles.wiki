# Installing Arch
### Follow the [install guide](https://wiki.archlinux.org/index.php/installation_guide) on the arch wiki
- Hints
  - I use cfdisk for the partitioning and select dos if I am using a normal bios system
  - If you need more help you might want to reference [this](https://www.youtube.com/watch?v=HpskN_jKyhc) video
### Setting up grub
Follow the instructions [here](https://wiki.archlinux.org/index.php/GRUB#Installation).
Before restarting be sure to install and enable the dhcpcd service
### Installing xorg
Note: You may need to install drivers for you respective graphics card for more information look [here](https://wiki.archlinux.org/index.php/xorg) in the driver installation section
```sh
sudo pacman -S xorg
```
### Installing a display manager
- I3
```sh
sudo pacman -S i3-gaps i3-status
```
- BSPWM
```sh
sudo pacman -S bspwm sxhkd
```
- DWM
```sh
git clone https://github.com/nichtj3/dwm
cd dwm
sudo make install
```
### Installing the programs I commonly use
- yay
- NVIM
- Tmux
- Docker