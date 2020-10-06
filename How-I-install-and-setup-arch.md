# Installing Arch
### Follow the [install guide](https://wiki.archlinux.org/index.php/installation_guide) on the arch wiki
- Hints
  - I use cfdisk for the partitioning and select dos if I am using a normal bios system
  - If you need more help you might want to reference [this](https://www.youtube.com/watch?v=HpskN_jKyhc) video for bios and this [video](https://youtu.be/PQgyW10xD8s)      for efi systems
### Setting up grub
Follow the instructions [here](https://wiki.archlinux.org/index.php/GRUB#Installation).
Before restarting be sure to install and enable the dhcpcd service 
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
### Creating a user
```sh
useradd -md /home/username -G wheel,audio,video,optical,storage username
passwd username
```
After doing this you probably want to allow this user to use sudo. To do this run this command and un-comment a line allowing users of the wheel group to run sudo commands
```sh
EDITOR=nvim;visudo
``` 
### Installing the programs I commonly use
Installing yay
```sh
pacman -S --needed git base-devel
git clone https://aur.archlinux.org/yay.git
cd yay
makepkg -si
```
Installing terminal programs I use all the time
```sh
sudo pacman -S git tmux zsh neovim fnm lsd ranger
``` 
Installing docker
```sh
sudo pacman -S docker
sudo systemctl start docker
sudo systemctl enable docker
sud usermod -aG docker username
```

Installing my dotfiles
```sh
git clone https://github.com/nichtj3/dotfiles
cd dotfiles
./install shared

# This is because of a stupid line in my gitconfig that breaks git sometimes
rm ~/.gitconfig

exec zsh
./install shared
```