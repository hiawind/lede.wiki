Welcome to the lede wiki!

1. 预先下载dl库，避免编译过程中下载造成的失败。

make download V=s

2. 分区size修改后

在 > Kernel modules > Filesystems 选上 kmod-fs-f2fs 就可以了

3. 修改kernel版本

 target/linux/x86/Makefile
