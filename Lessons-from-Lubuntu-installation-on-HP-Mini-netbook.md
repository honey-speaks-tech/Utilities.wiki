# Lessons from Lubuntu installation on HP Mini netbook

***
### Lubuntu bootable image creation
    - https://isaacs.pw/2020/06/installing-linux-lubuntu-20-04-lts-onto-a-pipo-x7-mini-pc-intel-z3736f/

### Address the need of 32 bit bootloader with a 64 bit ISO for Intel Atom processors
    - http://linuxiumcomau.blogspot.com/2017/06/customizing-ubuntu-isos-documentation.html
    - Linuxium.com has a script named isorespin.sh which offers the ability to:
      - Add a GRUB 32-bit bootloader to allow ISOs to boot on the many Intel Atom devices limited by their BIOS.
      - Add functionality to boot ISOs on any Intel Apollo device regardless of the BIOS settings.
      - Upgrade the kernel to the latest mainline version or to a specific version to benefit from recent patch functionality e.g. for audio and wifi/bluetooth or to use a rolling (HWE) kernel.
      - Add (or remove) repositories, software packages, scripts and files to allow the installation of firmware and favourite programs.
      - Preseed or perform set-up commands and scripts and also change system defaults and kernel boot parameters.
      - Add persistence so that the ISO can retain data, installed software packages and settings across reboots.
      - Create a server ISO that works on both 32-bit and 64-bit bootloaders found on various low cost Intel Atom mini PCs or one that works on the more recent Apollo and Gemini Lake mini PCs.

### USB mass storage device failed to attach inside Ubuntu VM running on Virtualbox 6.1
    - Install Virtualbox extension pack for corresponding Virtualbox version from Oracle website.
    - Configure controller inside Virtualbox Settings -> USB and optionally add USB filter.
    - Once VM is running, there you go!

### DNS not resolving in Ubuntu 20.04
   - https://www.ricmedia.com/set-permanent-dns-nameservers-ubuntu-debian-resolv-conf/
   - Install resolvconf package
   - Set DNS servers in resolv.conf using head file