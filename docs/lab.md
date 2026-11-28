# Disposable encryption lab

Use a new private directory on a dedicated test system with adequate free space. The following creates a new regular file, not a physical disk. It modifies only the lab file and requires interactive confirmation and a lab-only passphrase.

```bash
umask 077
LAB=$(mktemp -d "$HOME/luks-lab.XXXXXXXX") || exit 1
IMG="$LAB/volume.img"
truncate -s 128M "$IMG" || exit 1
test -f "$IMG" && test ! -L "$IMG" || exit 1
cryptsetup luksFormat --type luks2 "$IMG"
cryptsetup luksDump "$IMG"
```

Stop if any command fails. Never substitute a real device for IMG. No mapping or filesystem is created by this example. Keep the lab separate from production storage.
