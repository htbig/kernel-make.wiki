Welcome to the kernel-make wiki!
#准备工作
1:下载Linux kernel:http://mirrors.ustc.edu.cn/linux.git/
2:安装qemu
#安装过程
1:cd linux
2:make defconfig
3:make -j10编译出Kernel: arch/x86/boot/bzImage和modules
4:make modules_install安装modules
5:make install安装内核到宿主机
6:起虚拟机:qemu-system-x86_64 -enable-kvm -vnc :22(这样启动没有启动盘)
7:创建磁盘:qemu-img create -f qcow2 centos.qcow2 100G
8:qemu-system-x86_64 -enable-kvm -vnc :22 -hda centos.qcow2(会提示not a bootable disk)
9:下载centos ISO(wget http://mirrors.aliyun.com/centos/7.4.1708/isos/x86_64/http://mirrors.aliyun.com/centos/7.4.1708/isos/x86_64/)
10:

