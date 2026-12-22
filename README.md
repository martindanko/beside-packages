# BeSide packages

The pacman repository for BeSide, for Arch and CachyOS on x86_64. It is filled
automatically; nothing here is edited by hand.

Trust the signing key once:

```sh
key=$(mktemp)
curl -fL -o "$key" https://raw.githubusercontent.com/martindanko/beside-packages/main/beside-packages.gpg
sudo pacman-key --add "$key"
sudo pacman-key --lsign-key DF1AEF021706250A869C07B89645C56949A705C0
```

Add this to the end of `/etc/pacman.conf`:

```ini
[beside]
SigLevel = Required
Server = https://github.com/martindanko/beside-packages/releases/download/x86_64
```

Then run `sudo pacman -Syu beside-git`.
