# Backup and recovery

Maintain tested independent data backups. A LUKS header backup is not a data backup and may retain older keyslots. Protect it as sensitive material, store it separately and never upload it to GitHub. Follow the cryptsetup luksHeaderBackup manual for your verified device and a new protected destination. Test recovery on a disposable clone, not the original volume. Header restoration can overwrite metadata and must not be attempted on an active production volume. Preserve original evidence and consult the upstream documentation before recovery.
