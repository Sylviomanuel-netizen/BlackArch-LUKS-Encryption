![BLACKARCH OPS | LUKS Encryption](file_0000000036e081f5b24b49f5402750fa.png)

<h1 align="center">BlackArch LUKS Encryption</h1>

<p align="center"><strong>BLACKARCH OPS | Research &amp; Investigation</strong></p>

<p align="center">
<img alt="Linux" src="https://img.shields.io/badge/Linux-101015?style=for-the-badge&amp;logo=linux&amp;logoColor=E82127">
<img alt="BlackArch" src="https://img.shields.io/badge/BlackArch-101015?style=for-the-badge&amp;logo=archlinux&amp;logoColor=E82127">
<img alt="LUKS1" src="https://img.shields.io/badge/LUKS1-101015?style=for-the-badge&amp;logoColor=E82127">
<img alt="LUKS2" src="https://img.shields.io/badge/LUKS2-101015?style=for-the-badge&amp;logoColor=E82127">
<img alt="dm-crypt" src="https://img.shields.io/badge/dm--crypt-101015?style=for-the-badge&amp;logoColor=E82127">
<img alt="NVMe" src="https://img.shields.io/badge/NVMe-101015?style=for-the-badge&amp;logoColor=E82127">
<img alt="Encryption" src="https://img.shields.io/badge/Encryption-101015?style=for-the-badge&amp;logoColor=E82127">
<img alt="Recovery" src="https://img.shields.io/badge/Recovery-101015?style=for-the-badge&amp;logoColor=E82127">
</p>

[Español](README.es.md) · [cryptsetup upstream](https://gitlab.com/cryptsetup/cryptsetup)

Independent Linux storage encryption research and practical educational documentation. This revision has not been newly lab-tested.

## Documentation

| Module | Purpose |
| --- | --- |
| [Architecture](docs/architecture.md) | LUKS and dm-crypt fundamentals |
| [Inspection](docs/inspection.md) | Read-only storage checks |
| [Disposable lab](docs/lab.md) | LUKS2 on a regular test file |
| [Backup and recovery](docs/backup-recovery.md) | Preserve data and sensitive metadata |
| [Migration planning](docs/migration.md) | LUKS1 and LUKS2 compatibility |
| [Security policy](SECURITY.md) | Safe reporting and operational boundaries |

**Warning:** formatting and metadata restoration can permanently destroy access to data. Never use production disks for the lab. Encryption at rest does not protect an unlocked compromised host.

## References

- [ArchWiki dm-crypt](https://wiki.archlinux.org/title/Dm-crypt)
- [cryptsetup](https://gitlab.com/cryptsetup/cryptsetup)

## BLACKARCH OPS portfolio

[Main profile](https://github.com/Sylviomanuel-netizen) · [BlackArch-Android](https://github.com/Sylviomanuel-netizen/BlackArch-Android) · [RestlessOS-Moto-G-2025](https://github.com/Sylviomanuel-netizen/RestlessOS-Moto-G-2025) · [BlackArch-OPS-Dotfiles](https://github.com/Sylviomanuel-netizen/BlackArch-OPS-Dotfiles) · [GrapheneOS-Installation-Guide](https://github.com/Sylviomanuel-netizen/GrapheneOS-Installation-Guide) · [GrapheneOS-Privacy-Guide](https://github.com/Sylviomanuel-netizen/GrapheneOS-Privacy-Guide.) · [Whonix-Installation-Guide](https://github.com/Sylviomanuel-netizen/Whonix-Installation-Guide) · [BlackArch-Installation-Guide](https://github.com/Sylviomanuel-netizen/BlackArch-Installation-Guide)

Independent educational project, not affiliated with upstream developers.
