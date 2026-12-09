# comus3: a pacman repository

Signed binary packages for Arch Linux (x86_64): cutroom, hyprtools, keystick, notifytools, presencelock, tapebox.
Each one is built from the public release tag of its own repository, by its `packaging/PKGBUILD`.

## Use it

Trust the signing key (once):

    curl -fsSLO https://raw.githubusercontent.com/comus3/arch-repo/main/comus3.gpg
    gpg --show-keys comus3.gpg      # must show 4BDE3930551EC3D27840CE0A7702B773B70EA306
    sudo pacman-key --add comus3.gpg
    sudo pacman-key --lsign-key 4BDE3930551EC3D27840CE0A7702B773B70EA306

Add to `/etc/pacman.conf`:

    [comus3]
    Server = https://raw.githubusercontent.com/comus3/arch-repo/main/$arch

Then `sudo pacman -Sy` and install by name. Updates come with `pacman -Syu`.

## Without this repository

Every package builds from its own repository: clone it, then `cd packaging && makepkg -si`.

This branch is rewritten at each publication (one commit, no history of old packages).
