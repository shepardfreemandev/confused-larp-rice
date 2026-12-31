## confused-larp-rice

Hello everyone,

I'm shepardfreeman and this is my main and first ever Hyprland rice.

This rice is heavily inspired by Zeibytes (https://github.com/Zeibytes) 
Also shoutout to him cuz he's my favorite linux content creator.

First of all you'll need to install the dependencies which are:

[WARNING: YOU'LL NEED TO HAVE AN AUR HELPER INSTALLED OR CLONE THE AUR REPO FOR SOME PACKAGES]

- Hyprland (Arch = sudo pacman -S hyprland)
- Hyprlauncher (Arch = sudo pacman -S hyprlauncher)
- Waybar (Arch = sudo pacman -S waybar)
- Kitty (Arch = sudo pacman -S kitty)
- Swaybg (Arch = sudo pacman -S swaybg)
- JetBrains Mono Nerd Font (Arch = sudo pacman -S ttf-jetbrains-mono-nerd)
- Font Awesome 6 Free (should come preinstalled)
- Sans Serif (should come preinstalled if you have any gnome-related package)
- wlogout (Arch = paru -S wlogout or yay -S wlogout)

Note: Before copying, i recommend backing up your current Hyprland dotfiles in case something 
goes wrong

Once you installed all the dependencies, clone the repo:

```bash
git clone https://github.com/shepardfreemandev/confused-larp-rice.git
cd confused-larp-rice
```

Now you'll need to move some folders to your .config folder:

```bash
cp -r waybar ~/.config/
cp -r hypr ~/.config/
cp hyprlauncher/hyprtoolkit.conf ~/.config/hypr/
cp -r kitty ~/.config
cp -r wallpapers ~
```

Well done, Now you can reload your Hyprland session...

Hope you like it!

## License

This project is licensed under the GNU General Public License (GPL). See the LICENSE file for details.
