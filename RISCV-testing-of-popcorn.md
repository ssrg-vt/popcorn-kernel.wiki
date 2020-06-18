Overview
--------
This tutorial details the steps to test x86 , riscv testing of popcorn kernel. 

```
--------------   --------------
|   Node 0   |   |   Node 1   |
|            |   |            |
|    x86     |   |   riscv    |
| 10.4.4.100 |   | 10.4.4.101 |
--------------   --------------
|  qem-x86   |   |  qemu-riscv|
-------------------------------
|  linux-x86       linux-riscv|
|                             |   ------------
|         host (x86)          |   | Gateway  |
|          10.4.4.10          |---| 10.4.4.1 |--- Internet
-------------------------------   ------------

```


Prepare for the setup
---------------------
- The machine should have;
    - At least 20 GB of storage
    - 8 GB of RAM (qemu scripts below initiate VMs with 4 GB each. You can change `-m` option in the scripts to use different size of memory)

- Let's start with updating apt repository and install some utilities:
```
$ sudo apt-get update
$ sudo apt-get install build-essential libssl-dev libncursesw5-dev git curl bc
```
Download the patch files and support files
------------------------------------------


Compiling the RISCV GNU toolchain 
---------------------------------
- Follow the instructions to build and install riscv gnu toolchain.This build takes time. 
```
$ git clone --recursive https://github.com/riscv/riscv-gnu-toolchain.git
$ ./configure --prefix=/opt/riscv
$ make linux LINUX_TUPLE="riscv64-linux-gnu"
```
- Add the /opt/riscv/bin into environment PATH
$ export PATH=/opt/riscv/bin:$PATH
- Test if /opt/riscv/bin is present in $PATH
```
$echo $PATH 
**/opt/riscv/bin/**:/home/userr/bin:/usr/local/bin:/usr/bin:/bin:/usr/local/games:/usr/games:/sbin:/usr/sbin
```

Compiling the popcorn compiler with riscv support
-------------------------------------------------
- Instructions to build popcorn-compiler. This build takes around one hour. 
```
$ https://github.com/ssrg-vt/popcorn-compiler.git
$ cd popcorn-compiler
$ patch -p1 < popocorn-compiler.patch
```

