Welcome to the kernel-make wiki!
## 准备工作
* 下载Linux kernel:http://mirrors.ustc.edu.cn/linux.git/
* 安装qemu
## 安装过程
* cd linux
* make defconfig
* make menuconfig(打开virtio_pci,virio_blk磁盘驱动选项,virttmpfs,devtmpfs打开)
* make -j10编译出Kernel: arch/x86/boot/bzImage(bc commond not found,yum install bc)
* 起虚拟机:qemu-system-x86_64 -enable-kvm -vnc :22(这样启动没有启动盘)
* 创建磁盘:qemu-img create -f qcow2 centos.qcow2 100G
* qemu-system-x86_64 -enable-kvm -vnc :22 -hda centos.qcow2(会提示not a bootable disk)
* 安装系统盘(centos.qcow2)
* 下载centos ISO(wget http://mirrors.aliyun.com/centos/7.4.1708/isos/x86_64/http://mirrors.aliyun.com/centos/7.4.1708/isos/x86_64/)
* sudo /usr/bin/qemu-system-x86_64 -serial mon:stdio -enable-kvm -vnc :22 -drive file=~/ht/centos.qcow2,if=virtio -smp 8 -m 10240  -cdrom CentOS-7-x86_64-Minimal-1611.iso -boot order=dc(指定从cdrom起,写成cd就是先从disk启动)
* sudo /usr/bin/qemu-system-x86_64 -serial mon:stdio -enable-kvm -vnc :22 -drive file=~/ht/centos.qcow2,if=virtio -smp 8 -m 10240    -kernel ~/ht/linux/arch/x86/boot/bzImage -append "root=
/dev/vda1 console=ttyS0 ro"启动虚拟机

## gdb调试内核方法

* qemu-system-x86_64 -serial mon:stdio -enable-kvm  -drive file=/home/ht/centos.qcow2,if=virtio -smp 8 -m 1024 -kernel /home/ht/linux/arch/x86/boot/bzImage -append "root=/dev/vda1 console=ttyS0 ro nokaslr" -nographic -gdb tcp::25000
* gdb file vmlinux target remote :25000
