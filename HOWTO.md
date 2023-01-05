# Setup TFTP directory for Previous

```
mkdir -p ~/next/tftp/private/tftpboot
```

# Compile linux kernel
```
cd ~/next
sudo apt install -y git
git clone https://github.com/ramalhais/linux.git
cd linux
git checkout NeXT
sudo apt install -y gcc-12-m68k-linux-gnu make gcc flex bison
make ARCH=m68k next_fb_net_nfs_defconfig
./build-NeXT.sh
```

# If you don't want to compile the kernel, you can get it from the releases on github:
```
https://github.com/ramalhais/linux/releases
cd ~/Downloads
curl -JLO https://github.com/ramalhais/linux/releases/download/build%2F2022-09-29-01.38.27_6.0.0-rc7_15380a2d84505779653afd66cc8d29f61fac8c1e/vmlinux-NeXT-6.0.0-rc7
ln -sf ~/Downloads/vmlinux-NeXT-6.0.0-rc7 ~/next/tftp/private/tftpboot/boot
```
# Compile Previous NeXT emulator
```
sudo apt install -y subversion
cd ~/next
svn checkout https://svn.code.sf.net/p/previous/code/trunk previous-trunk
cd previous-trunk
patch -p0 < ~/next/linux/arch/m68k/tools/next/Previous.diff
sudo apt install -y cmake g++ libsdl2-dev libreadline-dev libpng-dev libpcap-dev
./configure
make -j$[$(nproc)*2]
sudo make install
```

# Start Previous

- Previous installs PROM files in /usr/local/bin but is unable to automatically use them, WTF?
You need to set this up in the menu ROM. 1.0 is for original NeXT Computer (68030 CPU), 2.5 is for non-Turbo machines (68040) and 3.3 for Turbo machines.
```
$ ls -1 /usr/local/bin/Rev_*
/usr/local/bin/Rev_1.0_v41.BIN
/usr/local/bin/Rev_2.5_v66.BIN
/usr/local/bin/Rev_3.3_v74.BIN
```

- In the Network menu you need to:
  - Enable "Guest Interface": Ethernet connected
  - Choose the tftp directory ex:/home/$USER/next/tftp.

# Running on real hardware
If you want to try this on real hardware, you will need to setup DHCPd and TFTP
Try following the netbsd instructions on setting up DHCP and TFTP:
https://www.netbsd.org/docs/network/netboot/intro.next68k.html

# Original patch and kernel image from circa 2000 by Zach Brown for 2.1.124 are attached in the first release