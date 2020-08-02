# Software

## Server OSes

* [FreeNAS](https://www.freenas.org/) - NAS software; FreeBSD based; based on ZFS
* [Proxmox](https://proxmox.com/en/) - Virtualization host software, based on Debian; runs virtual machines using KVM and containers using LXC; supports ZFS
* [UnRAID](https://unraid.net/) - NAS software + virtualization host + application server (Docker containers)
* [Open Media Vault](https://www.openmediavault.org/) - NAS software; Debian based. Supports running Docker containers with a plugin.

## Server Software

* [Pi-hole](https://pi-hole.net/) - DNS-based ad blocker
* [Running a Gopher server](https://prgmr.com/blog/gopher/2018/11/09/setting-up-gopherserver.html) - (in 2018)
* [NextCloud](https://nextcloud.com/) - Self-hosted "cloud" software to chat, email and share files (like Google Drive/OneDrive)

## Router OSes

* [pfsense](https://www.pfsense.org/)
* [opnsense](https://opnsense.org/)
* [VyOS](https://www.vyos.io/) - Open source, but you need to build your own installation image(s) if you do not subscribe
* [OpenWRT](https://openwrt.org/) - Can also run on "normal" PCs
* [MikroTik RouterOS](https://mikrotik.com/download) - the "x86" variant installs on bare hardware, use "Cloud Hosted Router" if the router is a VM. It supports all major VM platforms (kvm, hyper-v, vmware); needs a license key for full speed/to remove time limit

# Hardware

## NAS

* [Synology](https://www.synology.com/) - NAS manufacturer
* [QNAP](https://www.qnap.com/) - NAS manufacturer

## Hard disks

* [Western Digital hard disk guide](https://blog.westerndigital.com/wd-red-nas-drives/) - Red Plus or Red Pro don't use shingled magnetic recording (SMR)

## Routers

* [Ubiquiti EdgeRouter](https://www.ui.com/products/#edgemax) - Lots of do-it-yourself
* [Ubiquiti Unifi](https://www.ui.com/products/#unifi) - Managed router/wifi system, managed with a controller web app

# Backups

## Software

* [BorgBackup](https://borgbackup.readthedocs.io/en/stable/) - Encrypted block-level backups (so multiple copies don't cost multiple times the disk space remotely)
* [Backblaze](https://backblaze.com/)

## Backup services and cloud storage

* [Backblaze](https://backblaze.com/)
* [Hetzner Storage Box](https://www.hetzner.com/storage/storage-box) - Supports rsync, borg backups, and if you want, direct Samba access over the internet. Hosted in Europe.
* [Amazon S3 Glacier](https://aws.amazon.com/glacier/pricing/)
* [Azure Block blob](https://azure.microsoft.com/en-us/pricing/details/storage/blobs/) - Blob storage, "Archive" tier
* [Google Cloud Storage](https://cloud.google.com/storage/pricing) - Look for "Coldline" and "Archive" storage tiers

# Other useful links

* ["Homelab" subreddit](https://reddit.com/r/homelab)
* ["VFIO" subreddit](https://reddit.com/r/VFIO) - Pass through PCI(e) devices to your VM - use your 2080 in a Windows VM!
* [Explaining Computers](https://www.youtube.com/explainingcomputers) - YouTube channel with a lot of single-board computer reviews, and videos explaining how to use them.