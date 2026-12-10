# OldDeb verification

Boot, desktop, upgrade and persistence evidence for the
[OldDeb 12.4 release](https://github.com/qqqqr250/olddeb/releases/tag/v12.4)
and the earlier 12.x media, captured in QEMU (KVM) from the released
artifacts.

| Test | Setup | Result |
|---|---|---|
| i386 live ISO | 256 MB RAM, `qemu32`, CD-ROM | login as `user`/`live`, DHCP + DNS up, dhcpcd/zramswap/earlyoom active, passwordless sudo |
| amd64 live ISO | 512 MB RAM, `-cpu host`, CD-ROM | same, 64-bit kernel |
| i386 raw image | MBR/ext4 image, IDE disk | GRUB boots from disk, root mounted by UUID, `sudo` asks for the password |
| amd64 raw image | MBR/ext4 image, IDE disk | same, 64-bit |
| i386 persistence, partitioned | ext4 partition labelled `persistence`, `/ union` | file written to `/root` survived a reboot |
| i386 persistence, whole disk | whole disk ext4 labelled `persistence`, `/ union` | same |
| i386 ISO through Ventoy 1.1.18 | Ventoy on a 6 GB loop disk, BIOS, "Boot in normal mode" | ISO detected, ISOLINUX chainloaded, live system up, clean poweroff |
| i386 desktop (v12.1) | 512 MB RAM, `qemu32`, `startx` on tty1 | console first (no X before `startx`), then Xorg + Openbox + deshell panel, launcher and an xterm |
| amd64 desktop (v12.1) | 512 MB RAM, `-cpu host`, `startx` on tty1 | same, 64-bit |
| i386 raw image (v12.2) | 512 MB RAM, `qemu32`, 2.6 GB MBR/ext4 image as IDE disk | installed-system MOTD, no X before `startx`, `sudo` asks for the password; `startx` gives Xorg + Openbox + deshell, panel, launcher and an xterm |
| amd64 raw image (v12.2) | 512 MB RAM, `-cpu host`, 2.8 GB image as IDE disk | same, 64-bit |
| rootfs tarballs (v12.2) | content and package audit | deshell, xinitrc, launcher entries, Xorg and Openbox present; no SSH host keys or `/proc`, `/sys`, `/dev` contents |
| i386 live ISO, browser (v12.3) | 512 MB RAM, `qemu-system-i386`, `-cpu core2duo`, CD-ROM | `xdg-mime`/`x-www-browser`/`$BROWSER` point at Firefox ESR; `xdg-open` on a local HTML file opens Firefox and renders it |
| amd64 live ISO, browser (v12.3) | 1 GB RAM, `qemu-system-x86_64`, `-cpu core2duo` (no AVX), CD-ROM | `xdg-mime`/`x-www-browser`/`$BROWSER` point at Helium; `xdg-open` on a local HTML file opens Helium and renders it |
| amd64 live ISO, browser at 512 MB (v12.3) | 512 MB RAM, `qemu-system-x86_64`, `-cpu core2duo`, CD-ROM | same checks; Helium opens and renders after about 90 s (zram swap, network service restarts once) |
| i386 live ISO, packages + updates (v12.3) | 512 MB RAM, `qemu32`, CD-ROM | `olddeb-base`, `olddeb-desktop`, `olddeb-browser` and `olddeb-repo` 12.3 installed; repo enabled; `sudo apt-get update` fetches it at priority 500; `apt-get -s upgrade` reports nothing to do |
| amd64 live ISO, packages + updates (v12.3) | 512 MB RAM, `-cpu core2duo`, CD-ROM | same, 64-bit packages and repository |
| i386 live ISO, final browser (v12.3) | 512 MB RAM, `qemu32`, CD-ROM | Firefox ESR is the default for `http`/`https`, `x-www-browser` and `$BROWSER`; `xdg-open` renders the local page |
| amd64 live ISO, final browser (v12.3) | 512 MB RAM, `-cpu core2duo`, CD-ROM | Helium is the default for `http`/`https`, `x-www-browser` and `$BROWSER`; `xdg-open` renders the local page |
| i386 live ISO (v12.4) | 512 MB RAM, `qemu32`, CD-ROM | 12.4.1 packages, firewall active with `policy drop`, SSH listening but unreachable, repo at priority 500, clean upgrade, Firefox default, installer entry present (live only) |
| amd64 live ISO (v12.4) | 512 MB RAM, `-cpu core2duo`, CD-ROM | same, 64-bit; Helium launcher entry and icon present |
| i386 raw image (v12.4) | 512 MB RAM, `qemu32`, IDE disk | tty1 autologin starts Xorg + deshell; installer entry absent; firewall active/enabled; `sudo` asks for the password; Firefox ESR |
| amd64 raw image (v12.4) | 512 MB RAM, `-cpu core2duo`, IDE disk | same, 64-bit; Helium launcher entry and icon present |
| 12.4 → 12.4.1 upgrade (v12.4) | both chroots, live repo | `apt-cache policy` shows 12.4.1 at 500; four packages upgraded; installer entry removed; autostart file arrives; Helium entry/icon restored; ruleset parses |
| LUKS install (12.4.2 installer) | amd64, 8 GB blank disk, v12.4 ISO plus live 12.4.2 packages | LUKS2/PBKDF2 root, unencrypted `/boot`, `crypttab`/`fstab` written, GRUB loads the kernel, initramfs unlocks root at boot |
| Encrypted boot + public upgrade | installed disk, unlock at the initramfs prompt, public GitHub Pages repo | passphrase unlocks the root; plain `apt upgrade` installs `olddeb-base` 12.4.2 with `fetch`; MOTD reports LUKS |
| 12.4.1 → 12.4.2 upgrade | installed encrypted system, local 12.4.2 repo | plain `apt upgrade` installs `olddeb-base` 12.4.2 with `fetch`; MOTD and autologin setting preserved |
| fetch, amd64 + i386 (12.4.2) | live ISOs, 12.4.2 packages | static binaries run; `fetch --version`/benchmark work; transitional `olddeb-fetch` still installs |
| PCManFM (12.4.3) | amd64 live ISO, public repo | plain `sudo apt update && sudo apt upgrade` installs `olddeb-desktop` 12.4.3 and `pcmanfm` 1.3.2 + libfm/GTK2; after a session restart the launcher shows it with the Adwaita `system-file-manager` icon |
| Trash / GVFS (12.4.4) | amd64 live ISO, local 12.4.4 repo | plain `apt upgrade` installs `gvfs` + `gvfsd-trash`; `trash:///` lists discarded files, and PCManFM's Trash view loads without the "Operation not supported" error |
| PCManFM helpers (12.4.5) | amd64 + i386 live ISOs, local 12.4.5 repo | plain `apt upgrade` installs `gvfs-backends`, `gvfs-fuse`, `lxpolkit`, `xarchiver`, `p7zip-full`, `xdg-user-dirs`; `archive://` and `network:///` list, Trash still works; USB stick auto-mounts at `/media/user/OLDTEST`, PCManFM shows it with a thumbnail; zip menu offers Extract; lxpolkit runs and the XDG folders are seeded into Places |
| Languages (12.4.6) | amd64 + i386 live ISOs, local 12.4.6 repo | plain `apt upgrade` installs `locales-all` (502 locales), Noto Core/UI/CJK/emoji/mono and IBus; `olddeb-language de_DE.UTF-8 de` writes the locale and keyboard; the X session starts with `de_DE.UTF-8`, keyboard `de`, IBus (1424 engines) and PCManFM menus in German |
| Settings (12.4.7) | amd64 + i386 live ISOs, local 12.4.7 repo | plain `apt upgrade` installs `olddeb-settings`, `policykit-1` and `systemd-timesyncd`; all six pages render with the packaged gear icon; the session's lxpolkit agent authorises `timedatectl set-timezone Europe/Berlin` through `pkexec`, and the clock switches to CET |
| Display (12.4.7) | amd64 live ISO, local 12.4.7 repo | the Display page applied 1024x768 and wrote `~/.config/olddeb/display.conf`; reopening showed that mode and rotation selected; a left rotation survived an X restart through `xinitrc`; Reset to Automatic removed the file and restored 1280x800 |
| Store (12.4.8) | amd64 + i386 live ISOs, local 12.4.8 repo, dummy 1.0/1.1 package | plain `apt upgrade` installs the store, icon and launcher entry; the curated home, category, search, details and protected-package pages render; Refresh Package Lists, installing `cowsay`, upgrading the dummy package 1.0 → 1.1 and removing `cowsay` all run through the store's helper via `pkexec` and the session's lxpolkit agent; the updates page shows the badge and the 1.0 → 1.1 row, and the helper refuses `olddeb-base` removal and invalid names |
| Published repo (12.4.8) | fresh amd64 v12.4 live ISO, public GitHub Pages repository | `apt update` offered `olddeb-desktop` 12.4.1 → 12.4.8, and the documented `apt upgrade` planned all four OldDeb packages plus the 12.4.6/12.4.7 dependencies (129 new packages); `apt-get upgrade` correctly keeps `olddeb-base` and `olddeb-desktop` back, which is why the upgrade instructions use `apt` |
| Store catalogue (12.4.9) | amd64 + i386 live ISOs, 12.4.9 packages | plain `apt upgrade` installs `olddeb-desktop` 12.4.9; all 218 catalogue packages exist for the guest architecture, all 46 catalogue and category icon names resolve in the desktop theme, and the expanded home, Utilities, Games and search pages render |
| Published repo (12.4.9) | fresh amd64 v12.4 live ISO, public GitHub Pages repository | `apt update` offered `olddeb-desktop` 12.4.1 → 12.4.9, and the documented `apt upgrade` installed 12.4.9 with the 12.4.6/12.4.7 dependencies; all 218 catalogue packages are available |
| Graphical installer (12.5.0) | amd64 live ISO, 12.5.0 packages | the desktop wizard selected the virtio disk, set hostname, password, locale, keyboard, autologin, SSH and no encryption, showed the summary, then installed through the same engine with stage progress; the installed disk had `olddeb-pc`, `en_US.UTF-8`, `us`, Openbox autologin, SSH enabled, GRUB `OldDeb`/3 s, the installer module and no live entry, PolicyKit rule or `NOPASSWD` sudoers entry |
| Upgrade to 12.5.0 | installed 12.4.1 disk, public GitHub Pages repository | `sudo apt update && sudo apt upgrade` installed the four OldDeb 12.5.0 packages and their dependencies; the installer module appeared, the live-only files stayed absent, and the desktop still started |
| Artifact audit (12.5.0) | raw images amd64 + i386, rootfs tarballs amd64 + i386, installed target | both raw images and both rootfs tarballs contain the installer module but not the live desktop entry, PolicyKit rule or `NOPASSWD` sudoers entry |

## Logs

- [`smoke-i386-kvm.log`](verification/smoke-i386-kvm.log) — i386 live ISO
- [`smoke-amd64.log`](verification/smoke-amd64.log) — amd64 live ISO
- [`disk-i386.log`](verification/disk-i386.log) — i386 raw image
- [`disk-amd64.log`](verification/disk-amd64.log) — amd64 raw image
- [`persist-i386.log`](verification/persist-i386.log) — persistence, partitioned disk
- [`persist-flat-i386.log`](verification/persist-flat-i386.log) — persistence, whole disk
- [`ventoy-bios-i386.log`](verification/ventoy-bios-i386.log) — Ventoy BIOS boot
- [`ventoy-menu-i386.png`](verification/ventoy-menu-i386.png) — Ventoy menu screenshot
- [`desktop-i386.log`](verification/desktop-i386.log) — i386 `startx`: opt-in check, Xorg/Openbox/deshell, `_NET_SUPPORTING_WM_CHECK`
- [`desktop-amd64.log`](verification/desktop-amd64.log) — the same on amd64
- [`desktop-i386.png`](verification/desktop-i386.png) — the desktop (panel, wallpaper, Openbox title bar)
- [`launcher-i386.png`](verification/launcher-i386.png) — `Super+Space` launcher with Terminal and *Install OldDeb to disk*
- [`desktop-amd64.png`](verification/desktop-amd64.png) — amd64 desktop
- [`image-desktop-i386.log`](verification/image-desktop-i386.log) — v12.2 i386 raw image: console, login, `startx`, process and window checks
- [`image-desktop-amd64.log`](verification/image-desktop-amd64.log) — the same on the v12.2 amd64 image
- [`image-console-i386.png`](verification/image-console-i386.png) — i386 image at the tty1 login prompt, before `startx`
- [`image-console-amd64.png`](verification/image-console-amd64.png) — the same on amd64
- [`image-desktop-i386.png`](verification/image-desktop-i386.png) — i386 image desktop with an xterm
- [`image-launcher-i386.png`](verification/image-launcher-i386.png) — i386 image launcher
- [`image-desktop-amd64.png`](verification/image-desktop-amd64.png) — amd64 image desktop
- [`image-launcher-amd64.png`](verification/image-launcher-amd64.png) — amd64 image launcher
- [`rootfs-i386.log`](verification/rootfs-i386.log) — i386 tarball audit
- [`rootfs-amd64.log`](verification/rootfs-amd64.log) — amd64 tarball audit
- [`browser-i386.log`](verification/browser-i386.log) — v12.3 i386: Firefox ESR default and page render
- [`browser-i386.png`](verification/browser-i386.png) — Firefox ESR rendering the check page
- [`browser-amd64.log`](verification/browser-amd64.log) — v12.3 amd64: Helium default and page render
- [`browser-amd64.png`](verification/browser-amd64.png) — Helium rendering the check page
- [`browser-amd64-512mb.log`](verification/browser-amd64-512mb.log) — the same at 512 MB; browser launches slowly
- [`browser-amd64-512mb.png`](verification/browser-amd64-512mb.png) — Helium rendering at 512 MB
- [`updates-iso-i386-v123.log`](verification/updates-iso-i386-v123.log) — v12.3 i386 ISO: packages installed, repo fetch, clean upgrade
- [`updates-iso-amd64-v123.log`](verification/updates-iso-amd64-v123.log) — the same on amd64
- [`browser-iso-i386-v123.log`](verification/browser-iso-i386-v123.log) — v12.3 i386 ISO: Firefox ESR default and page render
- [`browser-iso-i386-v123.png`](verification/browser-iso-i386-v123.png) — Firefox ESR rendering the check page
- [`browser-iso-amd64-v123.log`](verification/browser-iso-amd64-v123.log) — v12.3 amd64 ISO: Helium default and page render
- [`browser-iso-amd64-v123.png`](verification/browser-iso-amd64-v123.png) — Helium rendering the check page
- [`live-iso-i386-v124.log`](verification/live-iso-i386-v124.log) — v12.4 i386 ISO: packages, firewall, blocked SSH, repo, defaults
- [`live-iso-amd64-v124.log`](verification/live-iso-amd64-v124.log) — the same on amd64
- [`installed-image-i386-v124.log`](verification/installed-image-i386-v124.log) — v12.4 i386 image: autologin → deshell, installer entry absent, firewall
- [`installed-image-i386-v124.png`](verification/installed-image-i386-v124.png) — the i386 image after boot, at the deshell desktop
- [`installed-image-amd64-v124.log`](verification/installed-image-amd64-v124.log) — the same on amd64, including the Helium icon
- [`installed-image-amd64-v124.png`](verification/installed-image-amd64-v124.png) — the amd64 image at the deshell desktop
- [`upgrade-12.4-to-12.4.1-v124.log`](verification/upgrade-12.4-to-12.4.1-v124.log) — live-repo upgrade; browser files and installer-entry cleanup
- [`luks-install-amd64-v1242.log`](verification/luks-install-amd64-v1242.log) — full LUKS install from the v12.4 ISO with the 12.4.2 installer
- [`luks-verify-amd64-v1242.log`](verification/luks-verify-amd64-v1242.log) — boot the encrypted install, unlock it, and check LUKS2, `crypttab`, GRUB and initramfs
- [`upgrade-encrypted-public-v1242.log`](verification/upgrade-encrypted-public-v1242.log) — unlock the encrypted disk, then plain `apt upgrade` from the public repo
- [`upgrade-12.4.1-to-12.4.2-v1242.log`](verification/upgrade-12.4.1-to-12.4.2-v1242.log) — plain `apt upgrade` pulls `olddeb-base` 12.4.2 and `fetch`
- [`fetch-i386-v1242.log`](verification/fetch-i386-v1242.log) — i386 static `fetch` and logo
- [`fetch-alias-amd64-v1242.log`](verification/fetch-alias-amd64-v1242.log) — amd64 `fetch` and the transitional `olddeb-fetch` package
- [`SHA256SUMS-v12.4.2`](verification/SHA256SUMS-v12.4.2) — checksums of the six 12.4.2 packages
- [`pcmanfm-1243.log`](verification/pcmanfm-1243.log) — 12.4.3 install on the live ISO; PCManFM packages and desktop entry
- [`aptupgrade-1243.log`](verification/aptupgrade-1243.log) — the exact `sudo apt update && sudo apt upgrade` flow installs PCManFM
- [`aptupgrade-1243-launcher.png`](verification/aptupgrade-1243-launcher.png) — launcher after the upgrade, PCManFM with its icon
- [`SHA256SUMS-v12.4.3`](verification/SHA256SUMS-v12.4.3) — checksums of the six 12.4.3 packages
- [`trash-1243.log`](verification/trash-1243.log) — `trash:///` before and after installing `gvfs` on a 12.4.3 system
- [`trash-1244.log`](verification/trash-1244.log) — 12.4.4 `apt upgrade` installs `gvfs`; `trash:///` lists a discarded file
- [`trash-1244.png`](verification/trash-1244.png) — PCManFM showing the Trash can after the 12.4.4 upgrade
- [`pcmanfm-1245-amd64.log`](verification/pcmanfm-1245-amd64.log) — 12.4.5: upgrade, archives, network, trash, USB mount, Places, thumbnails, extract menu
- [`pcmanfm-1245-i386.log`](verification/pcmanfm-1245-i386.log) — the same upgrade and session checks on i386
- [`pcmanfm-1245-home.png`](verification/pcmanfm-1245-home.png) — home window with the XDG folders in Places
- [`pcmanfm-1245-mounted.png`](verification/pcmanfm-1245-mounted.png) — the USB stick under Places after mounting
- [`pcmanfm-1245-usb.png`](verification/pcmanfm-1245-usb.png) — USB contents with the image thumbnail
- [`pcmanfm-1245-menu.png`](verification/pcmanfm-1245-menu.png) — zip context menu with Xarchiver's extract entries
- [`language-1246-amd64.log`](verification/language-1246-amd64.log) — amd64: upgrade to 12.4.6, 502 locales, Noto fonts, IBus engines, German session
- [`language-1246-amd64.png`](verification/language-1246-amd64.png) — amd64 desktop with PCManFM menus in German
- [`language-1246-i386.log`](verification/language-1246-i386.log) — the same on i386
- [`language-1246-i386.png`](verification/language-1246-i386.png) — i386 desktop with PCManFM menus in German
- [`settings-1247-amd64.log`](verification/settings-1247-amd64.log) — amd64: upgrade to 12.4.7, packaged icon resolved, six Settings pages, PolicyKit time-zone change
- [`settings-1247-amd64.png`](verification/settings-1247-amd64.png) — the Language page, with the gear icon in launcher, title bar and panel
- [`settings-1247-amd64-appearance.png`](verification/settings-1247-amd64-appearance.png) — the Appearance page: wallpaper, accent colour and panel controls
- [`settings-1247-i386.log`](verification/settings-1247-i386.log) — the same upgrade and session checks on i386
- [`settings-1247-i386.png`](verification/settings-1247-i386.png) — i386 Language page with the packaged icon
- [`display-1247.log`](verification/display-1247.log) — amd64: apply 1024x768, reopen the page, save a left rotation, restart X, reset to automatic
- [`display-1247.png`](verification/display-1247.png) — Display page with the saved 1024x768 mode and left rotation
- [`SHA256SUMS-v12.4.7`](verification/SHA256SUMS-v12.4.7) — checksums of the six 12.4.7 packages
- [`store-1248-amd64.log`](verification/store-1248-amd64.log) — amd64: upgrade to 12.4.8, helper guards, UI pages, PolicyKit refresh/install/upgrade/remove
- [`store-1248-amd64.png`](verification/store-1248-amd64.png) — the curated home page with featured applications and categories
- [`store-1248-amd64-search.png`](verification/store-1248-amd64-search.png) — full-archive search results for `cowsay`
- [`store-1248-amd64-details.png`](verification/store-1248-amd64-details.png) — package details with version, sizes, section and description
- [`store-1248-amd64-protected.png`](verification/store-1248-amd64-protected.png) — a protected OldDeb package, with no remove button
- [`store-1248-amd64-auth.png`](verification/store-1248-amd64-auth.png) — the lxpolkit authentication dialog for the store helper
- [`store-1248-i386.log`](verification/store-1248-i386.log) — the same upgrade and operations on i386
- [`store-1248-i386.png`](verification/store-1248-i386.png) — i386 home page, with Firefox ESR marked installed
- [`store-1248-i386-updates.png`](verification/store-1248-i386-updates.png) — the Updates page: badge, 1.0 → 1.1 row, Upgrade and Upgrade All
- [`store-1248-i386-details.png`](verification/store-1248-i386-details.png) — i386 details page
- [`SHA256SUMS-v12.4.8`](verification/SHA256SUMS-v12.4.8) — checksums of the six 12.4.8 packages
- [`public-repo-1248.log`](verification/public-repo-1248.log) — a fresh v12.4 live ISO upgrading from the published GitHub Pages repository with `apt upgrade`
- [`store-1249-amd64.log`](verification/store-1249-amd64.log) — amd64: upgrade to 12.4.9, 218/218 packages, icon names, expanded home/Utilities/Games/search pages
- [`store-1249-amd64-ui.log`](verification/store-1249-amd64-ui.log) — a clean screenshot pass on the upgraded amd64 system
- [`store-1249-amd64.png`](verification/store-1249-amd64.png) — the 12.4.9 home page with 218 applications across nine categories
- [`store-1249-amd64-utilities.png`](verification/store-1249-amd64-utilities.png) — the expanded Utilities category
- [`store-1249-amd64-games.png`](verification/store-1249-amd64-games.png) — the expanded Games category
- [`store-1249-amd64-search.png`](verification/store-1249-amd64-search.png) — full-archive search for `video editor`
- [`store-1249-i386.log`](verification/store-1249-i386.log) — the same upgrade, catalogue, icon and page checks on i386
- [`store-1249-i386-ui.log`](verification/store-1249-i386-ui.log) — a clean screenshot pass on the upgraded i386 system
- [`store-1249-i386.png`](verification/store-1249-i386.png) — i386 home page
- [`store-1249-i386-utilities.png`](verification/store-1249-i386-utilities.png) — i386 Utilities category
- [`store-1249-i386-games.png`](verification/store-1249-i386-games.png) — i386 Games category
- [`store-1249-i386-search.png`](verification/store-1249-i386-search.png) — i386 search results
- [`SHA256SUMS-v12.4.9`](verification/SHA256SUMS-v12.4.9) — checksums of the six 12.4.9 packages
- [`public-repo-1249.log`](verification/public-repo-1249.log) — a fresh v12.4 amd64 live ISO upgrading from the published GitHub Pages repository
- [`installer-125-amd64-summary.png`](verification/installer-125-amd64-summary.png) — the 12.5.0 wizard summary before writing the disk
- [`installer-125-amd64-progress.png`](verification/installer-125-amd64-progress.png) — the wizard progress page while copying the system
- [`installer-125-artifacts.log`](verification/installer-125-artifacts.log) — rootfs, raw-image and installed-target checks for the live-only files and the installer module
- [`upgrade-12.4.1-to-12.5.0.log`](verification/upgrade-12.4.1-to-12.5.0.log) — an installed 12.4.1 system upgrading from the public repository with `apt upgrade`
- [`SHA256SUMS-v12.5.0`](verification/SHA256SUMS-v12.5.0) — checksums of the five 12.5.0 packages
- [`SHA256SUMS-v12.4.6`](verification/SHA256SUMS-v12.4.6) — checksums of the six 12.4.6 packages
- [`SHA256SUMS-v12.4.4`](verification/SHA256SUMS-v12.4.4) — checksums of the six 12.4.4 packages
- [`SHA256SUMS-v12.4`](verification/SHA256SUMS-v12.4) — checksums of the seven release assets
- [`MANIFEST-v12.4.txt`](verification/MANIFEST-v12.4.txt) — sizes and artifact descriptions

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
