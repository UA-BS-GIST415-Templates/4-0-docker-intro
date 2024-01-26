# Docker: Installation Notes and Instructions

Installation instructions are different for Windows Home, Windows Pro/Enterprise and Mac. Depending upon your Operating System, please follow the instructions below 

## Docker Installation instructions for Windows Home
Make sure the following pre-requisits meet before proceeding Docker installation on Windows Home.
- Windows 10, version 1903 or higher.
- Enable the WSL 2 feature on Windows. For detailed instructions, refer to the [Microsoft documentation](https://docs.microsoft.com/en-us/windows/wsl/install-win10).
- The following hardware prerequisites are required to successfully run WSL 2 on Windows 10 Home:
  - 64 bit processor with [Second Level Address Translation - SLAT](https://www.howtogeek.com/73318/how-to-check-if-your-cpu-supports-second-level-address-translation-slat/)
  - 4GB system RAM
  - BIOS-level hardware virtualization support must be enabled in the BIOS settings. For more information, see [Virtualization](https://docs.docker.com/docker-for-windows/troubleshoot/#virtualization-must-be-enabled)
  - Download and install the [Linux kernel update package](https://docs.microsoft.com/en-us/windows/wsl/install-win10#step-4---download-the-linux-kernel-update-package)

Once above requirements are met you can install docker on your windows home machine. 
[https://docs.docker.com/docker-for-windows/install-windows-home/](https://docs.docker.com/docker-for-windows/install-windows-home/)


## Docker Installation instructions for Windows Pro/Enterprise
Make sure the following pre-requisits meet before proceeding Docker installation on Windows Pro/Enterprise.
- __Windows 10 64-bit__: Pro, Enterprise, or Education (Build 17134 or later)
- Hyper-V and Containers Windows features must be enabled. If Hyper-V is not enabled refer to the [Microsoft documentation](https://docs.microsoft.com/en-us/virtualization/hyper-v-on-windows/quick-start/enable-hyper-v)
- The following hardware prerequisites are required to successfully run Client Hyper-V on Windows 10:
  - 64 bit processor with [Second Level Address Translation (SLAT)](https://en.wikipedia.org/wiki/Second_Level_Address_Translation)
  - 4GB system RAM
  - BIOS-level hardware virtualization support must be enabled in the BIOS settings. For more information, see [Virtualization](https://docs.docker.com/docker-for-windows/troubleshoot/#virtualization-must-be-enabled).

Once above requirements are met you can install docker on your windows home machine. 
[https://docs.docker.com/docker-for-windows/install/](https://docs.docker.com/docker-for-windows/install/)


## Docker Installation instructions for Mac
Refer to the [Docker Documentation](https://docs.docker.com/docker-for-mac/install/). Please make sure that your machine meets the system requirement mentioned under System requirements.
