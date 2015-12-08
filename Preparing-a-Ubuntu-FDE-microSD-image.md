The following instructions illustrate how to manually prepare a Ubuntu images
for the USB armory with a full disk encryption and signed boot image setup.

These instructions, come from the assembly of
[these](https://github.com/inversepath/usbarmory/wiki/Preparing-a-bootable-microSD-image)
[three](https://gist.github.com/yann2192/f989143c86567237460e)
[pages](http://hacksr.blogspot.de/2012/05/ssh-unlock-with-fully-encrypted-ubuntu.html),
and some glue in-between.

Warning: to be really secure, this setup requires to fuse the hash of the
bootloader signing key in the SoC, this is not covered by this guide, refer to
the official
[documentation](https://github.com/inversepath/usbarmory/wiki/Secure-boot) to
perform this step when the install is completed.

Prerequisites
-------------

Ubuntu >= 14.10 x86_64
```
sudo apt-get install parted debootstrap binfmt-support qemu-user-static u-boot-tools wget git xz-utils tar cryptsetup-bin device-tree-compiler
```

Toolchain
---------

```
sudo apt-get install gcc-arm-linux-gnueabihf
export CROSS_COMPILE=/usr/bin/arm-linux-gnueabihf-
```

Root file system
----------------

Prepare the microSD:
```
export TARGET_DEV=/dev/mmcblk0     # pick the appropriate device name for your microSD card (e.g. /dev/sdb)
export TARGET_MNT=/mnt         # set the microSD root file system mounting path
export WORKING_DIR=~/working # where we will put our files (software we compile, keys, etc)
mkdir $WORKING_DIR
cd $WORKING_DIR
sudo parted $TARGET_DEV --script mklabel msdos
sudo parted $TARGET_DEV --script mkpart primary ext4 5M 128M # boot
sudo parted $TARGET_DEV --script mkpart primary ext4 128M 60G # root
sudo parted $TARGET_DEV --script mkpart primary ext4 60G 100% # other (not necessary for this setup)
sudo mkfs.ext4 ${TARGET_DEV}p1
sudo cryptsetup -v --cipher aes-xts-plain64 --key-size 512 --hash sha256 --iter-time 2000 --use-urandom --verify-passphrase luksFormat ${TARGET_DEV}p2
sudo cryptsetup luksOpen ${TARGET_DEV}p2 root
sudo mkfs.ext4 /dev/mapper/root
sudo mkdir $TARGET_MNT/boot
sudo mount ${TARGET_DEV}p1 $TARGET_MNT/boot
```


For Ubuntu 14.04 (Trusty):
```
wget http://cdimage.ubuntu.com/ubuntu-core/releases/14.04/release/ubuntu-core-14.04.3-core-armhf.tar.gz
sudo tar xvf ubuntu-core-14.04.3-core-armhf.tar.gz -C $TARGET_MNT
sudo wget https://raw.githubusercontent.com/inversepath/usbarmory/master/software/ubuntu_conf/ttymxc0.conf -O ${TARGET_MNT}/etc/init/ttymxc0.conf
sudo cp /usr/bin/qemu-arm-static ${TARGET_MNT}/usr/bin/qemu-arm-static
echo "nameserver 8.8.8.8" | sudo tee ${TARGET_MNT}/etc/resolv.conf
sudo sed -i 's/^# deb/deb/' ${TARGET_MNT}/etc/apt/sources.list
# the following assumes that the SD card on your setup machine will have the same name on the usbarmory
echo -e "${TARGET_DEV}p1    /boot    ext4    defaults 0    2" | sudo tee -a ${TARGET_MNT}/etc/fstab
echo -e "/dev/mapper/root    /   ext4    errors=remount-ro,discard 0       1" | sudo tee -a ${TARGET_MNT}/etc/fstab
echo -e "root ${TARGET_DEV}p2 none luks,discard" | sudo tee -a ${TARGET_MNT}/etc/crypttab
sudo chroot $TARGET_MNT apt-get update
sudo chroot $TARGET_MNT apt-get install -y openssh-server whois fake-hwclock
```

Finalize and set the password:
```
echo "ledtrig_heartbeat" | sudo tee -a ${TARGET_MNT}/etc/modules
echo "ci_hdrc_imx" | sudo tee -a ${TARGET_MNT}/etc/modules
echo "g_ether" | sudo tee -a ${TARGET_MNT}/etc/modules
echo "options g_ether use_eem=0 dev_addr=1a:55:89:a2:69:41 host_addr=1a:55:89:a2:69:42" | sudo tee -a ${TARGET_MNT}/etc/modprobe.d/usbarmory.conf
echo -e 'auto usb0\nallow-hotplug usb0\niface usb0 inet static\n  address 10.0.0.1\n  netmask 255.255.255.0\n  gateway 10.0.0.2'| sudo tee -a ${TARGET_MNT}/etc/network/interfaces
echo "usbarmory" | sudo tee ${TARGET_MNT}/etc/hostname
echo "usbarmory  ALL=(ALL) NOPASSWD: ALL" | sudo tee -a ${TARGET_MNT}/etc/sudoers
echo -e "127.0.1.1\tusbarmory" | sudo tee -a ${TARGET_MNT}/etc/hosts
sudo chroot $TARGET_MNT /usr/sbin/useradd -s /bin/bash -m usbarmory
sudo mkdir ${TARGET_MNT}/root/.ssh
sudo chmod 700 ${TARGET_MNT}/root/.ssh
```

Add your SSH public key in ```${TARGET_MNT}/root/.ssh/authorized_keys```

Kernel: Linux 4.3
-------------------

```
export ARCH=arm
wget https://www.kernel.org/pub/linux/kernel/v4.x/linux-4.3.tar.xz
tar xvf linux-4.3.tar.xz && cd linux-4.3
wget https://raw.githubusercontent.com/inversepath/usbarmory/master/software/kernel_conf/usbarmory_linux-4.3.config -O .config
wget https://raw.githubusercontent.com/inversepath/usbarmory/master/software/kernel_conf/imx53-usbarmory-common.dtsi -O arch/arm/boot/dts/imx53-usbarmory-common.dtsi
wget https://raw.githubusercontent.com/inversepath/usbarmory/master/software/kernel_conf/imx53-usbarmory.dts -O arch/arm/boot/dts/imx53-usbarmory.dts
make uImage LOADADDR=0x70008000 modules imx53-usbarmory.dtb
sudo cp arch/arm/boot/uImage ${TARGET_MNT}/boot/
sudo cp arch/arm/boot/dts/imx53-usbarmory.dtb ${TARGET_MNT}/boot/imx53-usbarmory.dtb
sudo make INSTALL_MOD_PATH=$TARGET_MNT ARCH=arm modules_install
sudo umount $TARGET_MNT
```

Initramfs with SSH
------------------

```
sudo chroot $TARGET_MNT apt-get install openssh-server dropbear
sudo mount -o bind /dev/ ${TARGET_MNT}/dev
sudo chroot $TARGET_MNT
mount -t proc proc /proc
mount -t sysfs sysfs /sys/
echo "DROPBEAR=y" >> /etc/initramfs-tools/initramfs.conf
cp /etc/dropbear/dropbear_* /etc/initramfs-tools/etc/dropbear/
apt-get install cryptsetup
cat <<EOF >/usr/share/initramfs-tools/hooks/armory
#! /bin/sh -e

PREREQ=""

prereqs () {
        echo "$PREREQ"
}

case $1 in
prereqs)
        prereqs
        exit 0
        ;;
esac

. /usr/share/initramfs-tools/hook-functions

manual_add_modules ledtrig_heartbeat
manual_add_modules ci_hdrc_imx
manual_add_modules g_ether
manual_add_modules g_cdc
manual_add_modules usb_f_ecm

exit 0
EOF
chmod +x /usr/share/initramfs-tools/hooks/armory

cat <<EOS >/usr/share/initramfs-tools/hooks/crypt_unlock
#!/bin/sh

PREREQ="dropbear"

prereqs() {
    echo "$PREREQ"
}

case "\$1" in
    prereqs)
        prereqs
        exit 0
    ;;
esac

. "\${CONFDIR}/initramfs.conf"
. /usr/share/initramfs-tools/hook-functions

if [ "\${DROPBEAR}" != "n" ] && [ -r "/etc/crypttab" ] ; then
    cat > "\${DESTDIR}/bin/unlock" << EOF
#!/bin/sh
if PATH=/lib/unlock:/bin:/sbin /scripts/local-top/cryptroot; then
    kill \\\`ps | grep cryptroot | grep -v "grep" | awk '{print \\\$1}'\\\`
    kill \\\`ps | grep dropbear | grep -v 'grep' | tail -1 | awk '{print \\\$1}'\\\`
    exit 0
fi
exit 1
EOF

    chmod 755 "\${DESTDIR}/bin/unlock"

    mkdir -p "\${DESTDIR}/lib/unlock"
cat > "\${DESTDIR}/lib/unlock/plymouth" << EOF
#!/bin/sh
[ "\\\$1" == "--ping" ] && exit 1
/bin/plymouth "\\\$@"
EOF

    chmod 755 "\${DESTDIR}/lib/unlock/plymouth"

    echo To unlock root-partition run "unlock" >> \${DESTDIR}/etc/motd

fi
EOS

chmod +x /usr/share/initramfs-tools/hooks/crypt_unlock

cat <<EOF >/usr/share/initramfs-tools/scripts/init-premount/00usbnet
#!/bin/sh

set -e

case "\${1}" in
        prereqs)
                exit 0
                ;;
esac

. /scripts/functions

modprobe ledtrig_heartbeat
modprobe ci_hdrc_imx
modprobe usb_f_ecm
modprobe g_ether use_eem=0 dev_addr=1a:55:89:a2:69:41 host_addr=1a:55:89:a2:69:42

exit 0
EOF

chmod +x /usr/share/initramfs-tools/scripts/init-premount/00usbnet
mkdir /etc/initramfs-tools/root/.ssh/
chmod 700 /etc/initramfs-tools/root/.ssh/
cp /root/.ssh/authorized_keys  /etc/initramfs-tools/root/.ssh/
update-initramfs -u -k 4.3.0
umount /proc/
umount /sys/
exit
```

Bootloader: U-Boot 2015.10
--------------------------

```
wget ftp://ftp.denx.de/pub/u-boot/u-boot-2015.10.tar.bz2
tar xvf u-boot-2015.10.tar.bz2 && cd u-boot-2015.10
echo -e "CONFIG_FIT=y\nCONFIG_FIT_VERBOSE=y\nCONFIG_FIT_SIGNATURE=y\nCONFIG_DM=y\nCONFIG_RSA=y\nCONFIG_OF_CONTROL=y\nCONFIG_OF_SEPARATE=y\n" >> configs/usbarmory_defconfig
sed -i 's@setenv bootargs console=${console} ${bootargs_default};@setenv bootargs console=ttyGS0,115200 console=${console} ip=10.0.0.1::10.0.0.2:255.255.255.0::usb0:none cryptdevice=/dev/mmcblk0p2:root root=/dev/mapper/root rw rootwait;@' include/configs/usbarmory.h
sed -i 's@ext2load mmc 0:1 ${kernel_addr_r} /boot/uImage;@if load ${devtype} ${devnum}:${bootpart} 0x80000000 /uImage; then@' include/configs/usbarmory.h
sed -i 's@ext2load mmc 0:1 ${fdt_addr_r} /boot/${fdtfile};@     bootm 0x80000000;@' include/configs/usbarmory.h
sed -i 's@bootm ${kernel_addr_r} - ${fdt_addr_r}@fi@' include/configs/usbarmory.h

make distclean
make usbarmory_config
make ARCH=arm tools
```

RSA key and cert
----------------

```
cd $WORKING_DIR
cp linux-4.3/arch/arm/boot/zImage . #FIXME PATH
cp linux-4.3/arch/arm/boot/dts/imx53-usbarmory.dtb
sudo cp ${TARGET_MNT}/boot/initrd.img-4.3.0 .
openssl genrsa -F4 -out ubootfit.key 2048
openssl req -batch -new -x509 -key ubootfit.key -out ubootfit.crt
```

You can use another name for your key but you should replace ```ubootfit``` in the next files by your key name.


Device tree source
------------------

Create the DTS (device tree source) of the control device tree which will be stored in the u-boot binary (later in the MBR):
```
cat <<EOF >uboot.dts
/dts-v1/;

/ {
   model = "Keys";
   compatible = "inversepath,imx53-usbarmory", "fsl,imx53";

   signature {
       key-ubootfit {
           required = "conf";
           algo = "sha256,rsa2048";
           key-name-hint = "ubootfit";
       };
   };
};
EOF

dtc -p 0x1000 uboot.dts -O dtb -o uboot.dtb
```

uboot.dtb is the control device tree, it'll be copied in the u-boot binary when we compile it. uboot.dtb doesn't contain the public key yet.

FIT image
---------

```
cat <<EOF >image.its
/dts-v1/;

/ {
   description = "USB Armory Kernel";
   #address-cells = <1>;

   images {
       kernel@1 {
           description = "kernel";
           data = /incbin/("./zImage");
           type = "kernel";
           arch = "arm";
           os = "linux";
           compression = "none";
           load = <0x70800000>;
           entry = <0x70800000>;
           hash@1 {
               algo = "sha256";
           };
       };

       ramdisk@1 {
           description = "initramfs";
           data = /incbin/("./initrd.img-4.3.0");
           type = "ramdisk";
           arch = "arm";
           os = "linux";
           compression = "gzip";
           load = <0x73000000>;
           entry = <0x73000000>;
           hash@1 {
               algo = "sha256";
           };
       };

       fdt@1 {
           description = "imx53-usbarmory.dtb";
           data = /incbin/("./imx53-usbarmory.dtb");
           type = "flat_dt";
           arch = "arm";
           compression = "none";
           load = <0x71000000>;
           entry = <0x71000000>;
           hash@1 {
               algo = "sha256";
           };
       };
   };

   configurations {
       default = "config@1";

       config@1 {
           description = "default";
           kernel = "kernel@1";
           ramdisk = "ramdisk@1";
           fdt = "fdt@1";
           signature@1 {
               algo = "sha256,rsa2048";
               key-name-hint = "ubootfit";
               sign-images = "kernel", "ramdisk", "fdt";
           };
       };
   };
};
EOF
$WORKING_DIR/u-boot-2015.10/tools/mkimage -D "-I dts -O dtb -p 2000" -f image.its uImage
```

It should output something like that:

```
FIT description: USB Armory Kernel
Created:         Mon Dec  7 01:09:08 2015
 Image 0 (kernel@1)
  Description:  kernel
  Created:      Mon Dec  7 01:09:08 2015
  Type:         Kernel Image
  Compression:  uncompressed
  Data Size:    2798248 Bytes = 2732.66 kB = 2.67 MB
  Architecture: ARM
  OS:           Linux
  Load Address: 0x70800000
  Entry Point:  0x70800000
  Hash algo:    sha256
  Hash value:   ac84f281684a04abce5045c278baf878048024fe34942513071f343f8e8d4cd1
 Image 1 (ramdisk@1)
  Description:  initramfs
  Created:      Mon Dec  7 01:09:08 2015
  Type:         RAMDisk Image
  Compression:  gzip compressed
  Data Size:    3950452 Bytes = 3857.86 kB = 3.77 MB
  Architecture: ARM
  OS:           Linux
  Load Address: 0x73000000
  Entry Point:  0x73000000
  Hash algo:    sha256
  Hash value:   a5d31bf6d6d7454bdb552477e3a2d7838d1cbd98b3859e77ff590b8caf67e817
 Image 2 (fdt@1)
  Description:  imx53-usbarmory.dtb
  Created:      Mon Dec  7 01:09:08 2015
  Type:         Flat Device Tree
  Compression:  uncompressed
  Data Size:    16878 Bytes = 16.48 kB = 0.02 MB
  Architecture: ARM
  Hash algo:    sha256
  Hash value:   25cf4d41be2b99d13ea6a9bb01885e5c828b59d834638f45416864502b28155f
 Default Configuration: 'config@1'
 Configuration 0 (config@1)
  Description:  default
  Kernel:       kernel@1
  Init Ramdisk: ramdisk@1
  FDT:          fdt@1

$WORKING_DIR/u-boot-2015.10/tools/mkimage -F -k ./ -K ./uboot.dtb -r uImage
sudo cp uImage ${TARGET_MNT}/boot/
cd $WORKING_DIR/u-boot-2015.10/
make distclean && make usbarmory_config && make ARCH=arm EXT_DTB=$WORKING_DIR/uboot.dtb
dd if=u-boot-dtb.imx of=$TARGET_DEV bs=512 seek=2 conv=fsync
sync
umount ${TARGET_MNT}/boot/
umount ${TARGET_MNT}/dev/
umount ${TARGET_MNT}
cryptsetup luksClose root
```

Connecting
----------

After successful image preparation the CDC Ethernet section of [Host
communication](https://github.com/inversepath/usbarmory/wiki/Host-communication)
can be followed for pointers on establishing SSH communication with the OpenSSH
server started by default by the installation.

2 seconds after plugging, the USB armory, you should be ready to SSH to it and
end up in busybox, just type ```unlock``` and cryptsetup should prompt for your
LUKS password. The line does not return after pressing Enter, just wait (around
30 seconds), if the password was successfully enterred, the SSH connection is
killed and the USB armory starts the Linux services, you should see the
retina-burning white LED flashing like a heartbeat, wait around 1 minute and
SSH again to your shiny new installation.


Updates
-------

To keep your device up-to-date, you must use the Ubuntu updates regularly. The
only thing that is not maintained by Ubuntu, is our custom kernel. You have the
choice to use the same technique as we did before (cross-compile + sign on an
external machine), or upload your key and u-boot on the USB armory to do the
updates from there. Beware, that compiling the kernel here will be very long,
but creating the boot image is not a problem.

If you want to install the signing setup on the USB armory, you can follow these
guidelines:

From the USB armory:

```
ssh root@10.0.0.1
ntpdate pool.ntp.org
apt-get install device-tree-compiler build-essential rsync
mkdir working # assume we will send all our setup files in there
```

For the host:

```
rsync -av $WORKING_DIR root@10.0.0.1:/root/working
ssh root@10.0.0.1
cd working/u-boot-2015.10/
make distclean
make usbarmory_config
make ARCH=arm tools
make ARCH=arm EXT_DTB=~/working/uboot.dtb
```

If you want to password-protect your key and destroy the unencrypted one:

```
openssl rsa -aes256 -in ubootfit.key -out ubootfit.encrypted.key
shred -u ubootfit.key
```

Here is a small script to update, sign and install a new boot image:

```
#!/bin/bash

set -e

cd /root/working
openssl rsa -in ubootfit.encrypted.key -out ubootfit.key
/root/working/u-boot-2015.10/tools/mkimage -D '-I dts -O dtb -p 2000' -f image.its uImage
/root/working/u-boot-2015.10/tools/mkimage -F -k ./ -K ./uboot.dtb -r uImage
cp /root/working/uImage /boot/
sync
shred -u ubootfit.key
```
Apparently, we need to decrypt manually our key, so we write it on disk and remove it afterward,
I don't know if there is a better way...

Make sure to keep your initramfs and kernel image outside of /boot when
building a new boot image, because this partition is unencrypted, only uImage
is necessary in /boot

The last (the most ?) important next step is to fuse the hash of the bootloader
signing key in the SoC, I have not tried it yet, the most up-to-date
information regarding this step is
[here](https://github.com/inversepath/usbarmory/wiki/Secure-boot)

Remember, that without this procedure, your bootloader only accepts uImages
signed with your key, but nothing prevents someone with access to your microSD
card to overwrite the bootloader and make it more friendly...

In the meantime, you can compare the checksum of your bootloader with the
original image you flashed with ```dd``` earlier (the size might change):

```
dd if=/dev/mmcblk0 of=boot bs=1 count=355328 skip=1024
md5sum boot
sha256sum boot
```
