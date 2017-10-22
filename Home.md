Welcome to the kernel-make wiki!
#准备工作
1:下载Linux kernel:http://mirrors.ustc.edu.cn/linux.git/
2:安装qemu
#安装过程
1:cd linux
2:make defconfig
3:make menuconfig(打开virtio_pci,virio_blk磁盘驱动选项,virttmpfs,devtmpfs打开)
4:make -j10编译出Kernel: arch/x86/boot/bzImage
5:起虚拟机:qemu-system-x86_64 -enable-kvm -vnc :22(这样启动没有启动盘)
6:创建磁盘:qemu-img create -f qcow2 centos.qcow2 100G
7:qemu-system-x86_64 -enable-kvm -vnc :22 -hda centos.qcow2(会提示not a bootable disk)
8:安装系统盘(centos.qcow2)
9:下载centos ISO(wget http://mirrors.aliyun.com/centos/7.4.1708/isos/x86_64/http://mirrors.aliyun.com/centos/7.4.1708/isos/x86_64/)
10:sudo /usr/bin/qemu-system-x86_64 -serial mon:stdio -enable-kvm -vnc :22 -drive file=~/ht/centos.qcow2,if=virtio -smp 8 -m 10240    -kernel ~/ht/linux/arch/x86/boot/bzImage -append "root=
/dev/vda1 console=ttyS0 ro"启动虚拟机

