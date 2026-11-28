# Read-only inspection

```sh
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
findmnt /
cryptsetup --version
```

After independently identifying an encrypted partition, `sudo cryptsetup luksDump /dev/DEVICE` displays its metadata without modifying it. Replace DEVICE with the verified partition, not the whole disk. Do not publish UUIDs, keyslot metadata or private device details unnecessarily. Never use dump-volume-key options.
