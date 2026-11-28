# Encryption architecture

LUKS stores metadata and keyslots for unlocking a dm-crypt mapping. The filesystem resides inside the unlocked mapping. Encryption protects data at rest, not data accessible to a running compromised system. LUKS2 supports newer metadata and key derivation options; LUKS1 remains relevant to existing installations. Neither format alone authenticates the boot chain.

Reference: https://gitlab.com/cryptsetup/cryptsetup
