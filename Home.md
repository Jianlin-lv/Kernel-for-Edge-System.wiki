# Deploy SEBA on MACCHIATObin
## Overview
The Marvell MACCHIATObin is a family of cost-effective and high-performance networking community boards targeting ARM64bit high end networking and storage applications. With a offering that include a fully open source software that include U-Boot, Linux, ODP and DPDK, the Marvell MACCHIATObin are optimal platforms for community developers and Independent Software Vendors (ISVs) to develop networking and storage applications. The default kernel configuration provided by Marvell does not meet the container's system requirements. So need to reconfigure and compile the kernel to meet SEBA operation，and also u-boot.We provide a kernel configuration file that has been verified on the [MACCHIATObin][1] board for developers to use.
## Prerequisites

## u-boot version used:
Kernel version used: **linux-4.14.22-armada-18.09**
MUSDK version used: **musdk-armada-18.09**




[1]: http://macchiatobin.net

