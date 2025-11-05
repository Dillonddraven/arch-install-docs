#  Arch Linux VM Installation Documentation
**Author:** Dillon Stinson  
**Course:** System Administration — Arch Installation Project  
**Date:** November 4th, 2025  

---

##  Overview
This document summarizes the manual installation of Arch Linux on a virtual machine using **UTM (x86_64 emulation)** on macOS.  
It is designed as my **personal guide** to manually install Arch Linux in my Mac environment and to document all issues encountered along the way.  

---

## ️ VM Setup
| Component | Configuration |
|------------|----------------|
| **Virtualization Software:** | UTM 4.x (macOS) |
| **Architecture:** | x86_64 (emulated with UTM) |
| **CPU / RAM:** | 4 Cores / 4 GB RAM |
| **Disk:** | 20 GB (QCOW2, VirtIO Block) |
| **Boot Mode:** | UEFI |
| **ISO Name:** | `archlinux-2025.10.01-x86_64.iso` |
| **ISO Link:** | [https://mirror.adectra.com/archlinux/iso/2025.11.01/](https://mirror.adectra.com/archlinux/iso/2025.11.01/) |

---

###  Notes
- Initially, I used VMware Fusion but ran into EFI/boot issues.  
  UTM provided more control and worked consistently with macOS, though it was a bit slower.  
- Verified that the ISO boots to the **“Arch Linux install medium (x86_64, UEFI)”** option.  

---

## Partitioning the Disk
After booting into the live ISO:

```bash
fdisk /dev/vda

| Partition   | Size     | Type             | Purpose            |
| ----------- | -------- | ---------------- | ------------------ |
| `/dev/vda1` | 512 MB   | EFI System       | Bootloader (FAT32) |
| `/dev/vda2` | ~19.5 GB | Linux filesystem | Root filesystem    |

Commands inside fdisk
g              # GPT partition table
n  <Enter>     # partition 1
<Enter>        # choose default start
+512M          # choose EFI size
t 1            # set type to EFI System
n  <Enter>     # partition 2 (root)
<Enter>        # default start
<Enter>        # default end (use rest of the disk)
w              # write the changes

Formatting and Mounting
mkfs.fat -F32 /dev/vda1
mkfs.ext4 /dev/vda2
mount /dev/vda2 /mnt
mkdir /mnt/boot
mount /dev/vda1 /mnt/boot


The Base Installation
pacstrap -K /mnt base linux linux-firmware vim networkmanager grub efibootmgr

Installs the base Arch system, kernel, firmware, editor, networking tools, and GRUB

genfstab -U /mnt >> /mnt/etc/fstab
arch-chroot /mnt

System Config
ln -sf /usr/share/zoneinfo/US/Central /etc/localtime
hwclock --systohc
echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen
locale-gen
echo "LANG=en_US.UTF-8" > /etc/locale.conf
echo "archvm" > /etc/hostname
passwd

GRUB Bootloader (UEFI Fix)

Initially, I ran:
grub-install --target=i386-pc /dev/vda

Which booted into a Shell> prompt, meaning GRUB was installed for BIOS, not UWhich booted into a Shell> prompt, meaning GRUB was installed for BIOS, not UEFI.

I rebooted into the ISO and ran:
mount /dev/vda2 /mnt
mount /dev/vda1 /mnt/boot
arch-chroot /mnt
grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=GRUB
grub-mkconfig -o /boot/grub/grub.cfg
systemctl enable NetworkManager
exit
umount -R /mnt
reboot


After removing the ISO from UTM, the system booted cleanly to:
Arch Linux login:


The User & Sudo Setup
pacman -S sudo
useradd -m -G wheel -s /bin/bash dillon
useradd -m -G wheel -s /bin/bash codi
passwd dillon     # (set password to dillon(名前))
passwd codi       # (set password to codi(名前))


Edit sudoers:
EDITOR=vim visudo


Uncomment the line:
%wheel ALL=(ALL:ALL) ALL

Shell & Add-ons
Installing Zsh

pacman -S zsh
chsh -s /bin/zsh dillon
chsh -s /bin/zsh codi

Color & Aliases
echo 'alias ll="ls -lah --color=auto"' >> ~/.zshrc
echo 'alias grep="grep --color=auto"' >> ~/.zshrc
echo 'alias update="sudo pacman -Syu"' >> ~/.zshrc
echo 'alias please="sudo !!"' >> ~/.zshrc
echo 'export PROMPT="%F{green}%n@%m %F{blue}%~ %#%f "' >> ~/.zshrc

SSH Setup
pacman -S openssh
systemctl enable sshd
systemctl start sshd

GUI Desktop (XFCE & LightDM)
pacman -S xorg xfce4 lightdm lightdm-gtk-greeter
systemctl enable lightdm
systemctl start lightdm

Issues Encountered, Fixes, & Notes
Issue	Description	Resolution
GRUB dropping to Shell>	Installed GRUB for BIOS instead of UEFI	Reinstalled with --target=x86_64-efi
Disk not visible in /dev/	Wrong interface type in UTM (floppy 196 KB image)	Recreated drive as VirtIO Block (20 GB)
Booting to ISO repeatedly	ISO not detached after install	Set CD/DVD image to “None” or delete it in UTM
Missing visudo	Tried before installing sudo	Installed via pacman -S sudo
VMware detecting CD/DVD but failing to boot	Switched to UTM for better macOS compatibility	Able to complete install successfully

Summary / Rebuild Notes

If reinstalling:

Boot ISO (UEFI)

Use fdisk to create EFI (512 MB) + root partitions

Format and mount

Run pacstrap base system install

Generate fstab and arch-chroot

Configure timezone, locale, hostname, and password

Install GRUB with --target=x86_64-efi

Enable NetworkManager, reboot, and remove ISO

Add users, sudo, zsh, SSH, aliases, and XFCE GUI

My Takeaways

This project reinforced my understanding of how Linux boots, how filesystems are mounted, and how each package contributes to the system.
Troubleshooting GRUB and disk mounting in UTM made me appreciate quality documentation and methodical debugging.


---


