# OldDeb verification

Boot and persistence evidence for the
[OldDeb 12 v12 release](https://github.com/qqqqr250/olddeb/releases/tag/v12),
captured in QEMU (KVM) from the released artifacts.

| Test | Setup | Result |
|---|---|---|
| i386 live ISO | 256 MB RAM, `qemu32`, CD-ROM | login as `user`/`live`, DHCP + DNS up, dhcpcd/zramswap/earlyoom active, passwordless sudo |
| amd64 live ISO | 512 MB RAM, `-cpu host`, CD-ROM | same, 64-bit kernel |
| i386 raw image | MBR/ext4 image, IDE disk | GRUB boots from disk, root mounted by UUID, `sudo` asks for the password |
| amd64 raw image | MBR/ext4 image, IDE disk | same, 64-bit |
| i386 persistence, partitioned | ext4 partition labelled `persistence`, `/ union` | file written to `/root` survived a reboot |
| i386 persistence, whole disk | whole disk ext4 labelled `persistence`, `/ union` | same |
| i386 ISO through Ventoy 1.1.18 | Ventoy on a 6 GB loop disk, BIOS, "Boot in normal mode" | ISO detected, ISOLINUX chainloaded, live system up, clean poweroff |

## Logs

- [`smoke-i386-kvm.log`](verification/smoke-i386-kvm.log) — i386 live ISO
- [`smoke-amd64.log`](verification/smoke-amd64.log) — amd64 live ISO
- [`disk-i386.log`](verification/disk-i386.log) — i386 raw image
- [`disk-amd64.log`](verification/disk-amd64.log) — amd64 raw image
- [`persist-i386.log`](verification/persist-i386.log) — persistence, partitioned disk
- [`persist-flat-i386.log`](verification/persist-flat-i386.log) — persistence, whole disk
- [`ventoy-bios-i386.log`](verification/ventoy-bios-i386.log) — Ventoy BIOS boot
- [`ventoy-menu-i386.png`](verification/ventoy-menu-i386.png) — Ventoy menu screenshot

The logs are serial-console transcripts; they include the login, `/proc/cmdline`,
`lsblk`, network state and service status.

## Reproducing

Build or download an artifact, then from
[olddeb-build](https://github.com/qqqqr250/olddeb-build):

```sh
./scripts/test-qemu.sh i386 256              # live ISO
./scripts/test-qemu.sh i386 256 --persistence
```

The Ventoy test needs a disk with Ventoy installed, the ISO copied to its
exFAT partition, and a BIOS machine (or QEMU with an IDE disk).

## License

MIT
