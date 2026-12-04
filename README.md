# Liora Secure Boot

Secure Boot for [Liora Linux](https://github.com/DenkiKun), an Arch Linux based distribution: the pieces of the boot chain that must be signed, signed with Liora's key, and published as a pacman repository that updates itself.

| Package | What it is |
|---|---|
| `linux-liora` | Arch Linux's `linux` package, unchanged except that its EFI image is signed with the Liora key. Its modules keep Arch's signature (made with the key built into that kernel). |
| `nvidia-open-liora` | Arch Linux's `nvidia-open` modules, signed with the Liora key. Published only together with a matching `linux-liora`. |
| `liora-secureboot` | Fedora's shim (signed by Microsoft), a GRUB image signed with the Liora key, the `liora` certificate and the `liora-secureboot` command that installs them. |
| `liora-drivers` | Installs NVIDIA's driver (signed modules under `linux-liora`) on computers with a GeForce GTX 16, RTX 20 or newer card that do not have it yet. A dependency of `liora-secureboot`, so every Liora computer gets it. |
| `liora-branding` | Liora's look (logo, glass windows, cursors, sounds, boot splash), built from the Liora repository and kept in [`prebuilt/`](prebuilt/): published here so installed computers get its updates. |
| `waywallen-bin`, `plasma-wallpaper-waywallen`, `gnome-shell-extension-waywallen`, `waywallen-open-wallpaper-engine` | [Waywallen](https://github.com/waywallen/waywallen) (live wallpapers) and its Plasma, GNOME and Wallpaper Engine plugins, from their publishers' newest releases, checked against the SHA-256 GitHub records for each file ([`upstream.sh`](upstream.sh)). Rebuilt when a new release comes out, so installed computers get it with their next update; the Liora ISO builds the same recipes. |
| `vice-clipper` | [Vice](https://github.com/splitshotz/Vice) (game clips), from its newest release (the tagged source; GitHub records no checksum for it, so HTTPS only), with Liora's defaults: sharing off until turned on, and on Wayland the screen recorded through the desktop portal instead of KMS capture, which made windows flicker on KDE Plasma. Rebuilt when a new release comes out. |

The boot chain: UEFI firmware → shim (Microsoft UEFI CA) → GRUB (Liora key, enrolled as a MOK) → `linux-liora` (Liora key) → modules (Arch's build key, or the Liora key for NVIDIA).

## Signing keys

- Secure Boot certificate: [`keys/liora.pem`](keys/liora.pem) (`CN=liora, O=Liora Linux`), SHA-256 fingerprint `AA:39:27:58:88:34:55:36:2E:54:21:A5:DE:61:65:1F:F5:EE:B3:3C:09:CE:45:60:95:87:CA:D2:24:D5:A3:DB`.
- Package signing key: [`keys/liora-packages.asc`](keys/liora-packages.asc), fingerprint `58AE C268 281D B413 38EF 63B9 D0A7 9680 FBA6 7C8A`.

The private keys exist as repository secrets, used only by the workflow, and as an offline copy kept by the project owner.

## How it updates

[`.github/workflows/build.yml`](.github/workflows/build.yml) runs [`build.sh`](build.sh) every hour in an Arch Linux container. It downloads Arch's current `linux` and `nvidia-open` packages through pacman (which checks Arch's signatures), signs them, signs the packages and the database with the package key, and replaces the assets of the [`repo` release](../../releases/tag/repo). It also looks up the newest releases of Waywallen and Vice. When nothing new came out, it stops after comparing versions. It uploads the packages before the database that lists them, and removes a superseded package only one run later, so a computer that synced just before never asks for a file that is gone.

## Use

Liora's installer sets this up. By hand, on an Arch-based system with GRUB:

```sh
sudo pacman-key --add liora-packages.asc
sudo pacman-key --lsign-key 58AEC268281DB41338EF63B9D0A79680FBA67C8A
printf '\n[liora-secureboot]\nServer = https://github.com/DenkiKun/liora-secureboot/releases/download/repo\n' | sudo tee -a /etc/pacman.conf
sudo pacman -Sy linux-liora liora-secureboot     # and nvidia-open-liora with an NVIDIA card
sudo liora-secureboot install
```

On the next boot MokManager asks to enroll the `liora` certificate: choose *Enroll MOK*, *Continue*, *Yes*, and type the password `liora`. Then turn on Secure Boot in the firmware settings. `liora-secureboot status` shows what is in place.

When GRUB starts under Secure Boot the kernel command line also gets what Easy Anti-Cheat for Linux v2 checks: `lockdown=integrity lsm=landlock,lockdown,yama,integrity,bpf iommu.passthrough=0 intel_iommu=on module.sig_enforce=1 sysctl.kernel.kexec_load_disabled=1`. Fortnite refuses to start when kexec is only disabled after boot, so it has to be on the command line.

## Licenses

The scripts and recipes are GPL-3.0-or-later. The packages carry the licenses of what they contain: the Linux kernel (GPL-2.0), NVIDIA's open modules (MIT/GPL-2.0), shim (BSD-2-Clause) and GRUB (GPL-3.0-or-later).
