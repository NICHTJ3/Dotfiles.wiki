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
# If you don't want to use my dotfiles you will have to copy the default configs using the below commands
cp /usr/share/doc/bspwm/examples/bspwmrc ~/.config/bspwm/bspwmrc   
cp /usr/share/doc/bspwm/examples/sxhkdrc ~/.config/sxhkd/sxhkdrc
# You will also need to install the following
sudo pacman -S urxvt dmenu
```
- My DWM config
```sh
git clone https://github.com/nichtj3/dwm
cd dwm
sudo make install
sudo pacman -S sxhkd gnome-terminal firefox-developer-edition
```

### Using my dotfiles
So far I only have a dotfiles profile setup for dwm, to install that run:
```sh
cd dotfiles
./dots install -p dwm_arch
```