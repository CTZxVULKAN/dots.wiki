## Building DWM

* Put the `.dwm` folder in ~/

* Make all scripts under `.dwm/scripts/` executable
```
chmod +x <scriptname>
```
* Create a desktop entry for dwm under `/usr/share/xsessions/` with the following contents :

```
sudo touch /usr/share/xsessions/dwm.desktop
```

```
[Desktop Entry]
Encoding=UTF-8
Name=Dwm
Comment=Dynamic window manager
Exec=dwm
Icon=
Type=XSession
```

* Build dwm under `~.dwm/~`

```
cd .dwm
sudo make clean install
``` 

<br>


## Dwm dependencies
These are applications **absolutely** required by my dwm setup to function properly.

Install these **before** logging into dwm. 
```
* Kitty (Terminal)
* Pcmanfm (File browser)
* Psmisc (Proc utilities)
* Dunst (Notification Daemon)
* Feh (Wallpaper)
* Sxhkd (Hotkey daemon)
* Xsetroot (X window papameter)
* Betterlockscreen (Lockscreen)
* Rofi (Application launcher)
* Pamixer (Volume control for pulse audio)
```

<details>
  <summary>Install on Artix</summary>

```
sudo pacman -S kitty pcmanfm-gtk3 psmisc dunst feh sxhkd xorg-xsetroot betterlockscreen rofi pamixer 
```

</details>


<details>
  <summary>Install on Void</summary>

```
sudo xbps-install kitty pcmanfm psmisc dunst feh sxhkd xsetroot betterlockscreen rofi pamixer 
```

</details>


<br>


## Software suite

These are the applications that i use on a daily basis. 
```
* Firefox (Web browser)
* Brave (Web browser)
* Blueman (Bluetooth manager)
* Neovim (Editor)
* leafpad (Graphical Editor)
* Schildi Chat (Internet messenger)
* Signal (Internet messenger)
* Viewnior (Image viewer)
* Mpv (Media player)
* Zathura (Document viewer)
* Transmission (Torrent client)
* Xarchiver (Archive manager)
* ProtonVPN (VPN)
* Bitwarden (Password Manager)
```


<details>
  <summary>Install on Artix</summary>

```
sudo pacman -S firefox viewnior mpv transmission-gtk neovim blueman
yay -S l3afpad zathura schildichat-desktop-bin bitwarden-bin signal-desktop zathura-pdf-mupdf brave-bin xarchiver p7zip zip unzip unrar protonvpn-cli-ng
```

</details>

<details>
<summary>Install on Void</summary>

```
sudo xbps-install firefox viernior mpv transmission-gtk neovim blueman leafpad zathura zathura-pdf-mupdf Signal-Desktop xarchiver p7zip zip unzip unrar protonvpn-cli
``` 
> Note : Packages **brave schildichat & bitwarden** are *not available* in Void repositories yet. Use external sources for installation.

</details>


<br>


## Essential fonts
The following fonts are required by both dwm and browsers to properly display webpages.
```
* noto-fonts
* ttf-droid
* ttf-dejavu
* ttf-opensans 
* ttf-ubuntu-font-family
* ttf-windows
* ttf-roboto-slab
* ttf-apple-emoji
* ttf-fira-code
* siji-git
* ttf-unifont
* hellvetica 
* ttf-font-awesome
* nerd-fonts-complete
```
Copy the contents of the [fonts folder](https://github.com/CTZxVULKAN/dots/tree/main/fonts) to `~/.local/share/fonts` and run `fc-cache -f -v` to rebuild the font cache.

Note : Not all fonts are provied in the fonts folder. Some fonts need to be **manually installed** via the *package manager*.

<details>
<summary>Install on Artix</summary>

```
sudo pacman -S noto-fonts ttf-droid ttf-dejavu ttf-opensans ttf-ubuntu-font-family ttf-font-awesome
yay -S nerd-fonts-complete siji-git 
```

</details>

<details>
<summary>Install on Void</summary>

```
sudo xbps-install noto-fonts-ttf-extra fonts-droid-ttf dejavu-fonts-ttf ttf-opensans ttf-ubuntu-font-family font-awesome font-Siji nerd-fonts-ttf
```

</details>



<br>




## Theming

```
* Lxappearance (GTK theme manager)
```

<details>
  <summary>Install on Artix</summary>

```
yay -S lxappearance-gtk3
```

</details>


<details>
  <summary>Install on Void</summary>

```
sudo xbps-install lxappearance
```

</details>

Manual Installation of themes and icons

Extract all the contents under [themes](https://github.com/CTZxVULKAN/dots/tree/main/themes) & [icons](https://github.com/CTZxVULKAN/dots/tree/main/icons) folders in the repo. Copy the extracted themes to `~/.themes`  & icons to `~/.icons` and lx-appearance will automatically detect them.
