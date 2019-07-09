# Deploy Kubernetes and SEBA on MACCHIATObin
## Overview
The Marvell MACCHIATObin is a family of cost-effective and high-performance networking community boards targeting ARM64bit high end networking and storage applications. With a offering that include a fully open source software that include U-Boot, Linux, ODP and DPDK, the Marvell MACCHIATObin are optimal platforms for community developers and Independent Software Vendors (ISVs) to develop networking and storage applications. The default kernel configuration provided by Marvell does not meet the container's system requirements. So need to reconfigure and compile the kernel to meet SEBA operation，and also u-boot.We provide a kernel configuration file that has been verified on the [MACCHIATObin][1] board for developers to use.
## Prerequisites

U-boot version used: **u-boot-2018.03-armada-18.09**
Kernel version used: **linux-4.14.22-armada-18.09**
MUSDK version used: **musdk-armada-18.09**

## Kernel 18.09 compilation steps
The procedures to build kernel from source is almost the same, but there are still some points you need to pay attention to on MACCHIATObin board.
Download Kernel Source:

`mkdir -p ~/kernel/4.14.22`

`cd ~/kernel/4.14.22`

`git clone https://github.com/MarvellEmbeddedProcessors/linux-marvell .`

`git checkout linux-4.14.22-armada-18.09`

aaaaaa
```
create interface marvell pp2 name eth0
set interface state mv-ppio-0/0 up
```


Download MUSDK Package Marvell User-Space SDK(MUSDK) is a light-weight user-space I/O driver for Marvell's Embedded Networking SoC's. The MUSDK library provides a simple and direct access to Marvell's SoC blocks to networking applications and networking infrastrucutre:
`mkdir -p ~/musdk`
`git clone https://github.com/MarvellEmbeddedProcessors/musdk-marvell .`
`git checkout musdk-armada-18.09`







[1]: http://macchiatobin.net

