# Installing and setting up a window manager

### Installing xorg
Note: You may need to install drivers for you respective graphics card for more information look [here](https://wiki.archlinux.org/index.php/xorg) in the driver installation section
```sh
sudo pacman -S xorg
sudo pacman -S xorg-xinit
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