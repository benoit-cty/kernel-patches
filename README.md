# CM749 Bluetooth Patch Guide

This guide describes how to patch the Linux kernel modules for the CM749/CM748 Bluetooth adapter on Ubuntu.

Tested with Ugreen adaptor : idVendor=33fa, idProduct=0010.

## 1. Prepare Kernel Source

Download the source for your current running kernel. Ensure `deb-src` repositories are enabled in `/etc/apt/sources.list`.

```bash
# Create a working directory
mkdir -p ubuntu-source && cd ubuntu-source

# Download source
apt-get source linux-image-$(uname -r)

# Enter the source directory (folder name will vary based on version)
cd linux-hwe-*
```

## 2. Configure Build Environment

Copy the configuration from your running system:

```bash
cp /boot/config-$(uname -r) .config
cp /usr/src/linux-headers-$(uname -r)/Module.symvers .
```

**Critical Step:** Edit the `Makefile` to match your running kernel version exactly.

1. Check your running version:
   ```bash
   uname -r
   # Example output: 6.14.0-37-generic
   ```

2. Edit the top of `Makefile` so `VERSION`, `PATCHLEVEL`, `SUBLEVEL`, and `EXTRAVERSION` combine to match `uname -r`.
   *Example for 6.14.0-37-generic:*
   ```makefile
   VERSION = 6
   PATCHLEVEL = 14
   SUBLEVEL = 0
   EXTRAVERSION = -37-generic
   ```

3. Prepare the build scripts:
   ```bash
   make modules_prepare
   ```

**Verify:** Check the kernel release string matches `uname -r`:
```bash
head -n 1 include/config/kernel.release
```

## 3. Apply Patch

Apply the patch file (adjust path to where your patch is stored):

```bash
patch -p1 < ../../kernel-patches/cm749-bigpatch.patch
```

**Verify:** Check if the quirk was added to `btusb.c`:
```bash
grep "BTUSB_BROKEN_LOCAL_EXT_FEATURES" drivers/bluetooth/btusb.c
```

## 4. Compile Modules

Compile the Bluetooth subsystem and drivers:

```bash
make -j$(nproc) M=net/bluetooth
make -j$(nproc) M=drivers/bluetooth
```

**Verify:** Check that `.ko` files were created:
```bash
ls -l net/bluetooth/bluetooth.ko drivers/bluetooth/btusb.ko
```

## 5. Install Modules

Backup original modules and install the new ones:

```bash
# Backup
mkdir -p ~/module_backup/$(uname -r)/
sudo cp /lib/modules/$(uname -r)/kernel/net/bluetooth/bluetooth.ko.zst ~/module_backup/$(uname -r)/bluetooth.ko.zst.bak
sudo cp /lib/modules/$(uname -r)/kernel/drivers/bluetooth/btusb.ko.zst ~/module_backup/$(uname -r)/btusb.ko.zst.bak

# Compress new modules (Ubuntu uses zstd)
zstd -f net/bluetooth/bluetooth.ko
zstd -f drivers/bluetooth/btusb.ko

# Install
sudo cp net/bluetooth/bluetooth.ko.zst /lib/modules/$(uname -r)/kernel/net/bluetooth/
sudo cp drivers/bluetooth/btusb.ko.zst /lib/modules/$(uname -r)/kernel/drivers/bluetooth/
```

## 6. Update System & Reboot

Update module dependencies and initramfs:

```bash
sudo depmod -a
sudo update-initramfs -u
```

**Verify:** Check module info before rebooting (vermagic should match uname -r):
```bash
modinfo /lib/modules/$(uname -r)/kernel/drivers/bluetooth/btusb.ko.zst | grep vermagic
```

Reboot your system:
```bash
sudo reboot
```
