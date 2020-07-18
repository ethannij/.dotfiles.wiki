# Installing my dot files is a multi step process.
Installing the required programs
Removing conflicting configurations files
Using _Stow_

## Installing the required programs
**The required software:**  
  
alacritty  
dunst  
i3-gaps-rounded-git (https://aur.archlinux.org/i3-gaps-rounded-git.git)  
lf  
picom-ibhagwan-git (https://aur.archlinux.org/picom-ibhagwan-git.git)  
polybar  
rofi  
zsh  
ohmyzsh  
powerlevel10k  
stow
feh

## Using my dots
**Upon installing the programs above, it's time to apply my dotfiles!**

* Clone my repository to your home directory
`git clone https://github.com/ethannij/.dotfiles.git`

* cd into the newly cloned directory
`cd .dotfiles`

* Use the stow command to check for errors
`stow --adopt -nvSt ~ _folder_`

**If stow returns an error, delete your pre-existing configuration folders, and try again.**

**If stow returns no erros, remove the n from the command**
`stow --adopt -vSt ~ _folder_`

## Configuration

Your configuration files, and my .dotfiles folder have been symlinked.
Altering one will alter the other.
  
There are a few files you will need to configure in order to effectively use my dots.

**i3 config**
* Set the proper directory to your wallpaper on line 15. feh will set this on startup.
* set and chance the binding to your liking

**polybar config**
* On live 35, change your preferred monitor
* Set and change the modules how you like. They are set to the scripts folder provided.

That's about it. You should be able to use my dots without issue. If you want to customize further:
## OhMyZsh
__
