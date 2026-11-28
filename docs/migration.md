# LUKS1 and LUKS2 migration planning

Do not convert a working root volume simply because a newer format exists. Check bootloader, initramfs, recovery media, key derivation compatibility and cryptsetup version. Maintain verified data and header backups and test on a clone. Conversion and reencryption are different operations with different risks. This guide intentionally does not prescribe a production conversion command. See https://wiki.archlinux.org/title/Dm-crypt and the installed cryptsetup manuals.
