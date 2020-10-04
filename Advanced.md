### Contents
* [Custom Sensors Redirection](#custom-sensors-redirection)
* [Image Compatibility](#image-compatibility)
* [Hyper-V Isolation](#hyper-v-isolation)

## Custom Sensors Redirection

## Image Compatibility

PRTG is compatible with both Windows Server 2016 and 2019 based images when utilizing (mainly) 64-bit executables. When installing in Server Core 2019 based images, PrtgDocker will
automatically install the required fonts (Arial and Tahoma) required for PRTG's chart drawing library (Chart Director) that have been stripped from the base installation.

Attempting to use the 32-bit version of `PRTG Server` will cause immediate crashes upon starting when utilizing any version of PRTG using Themida anti-cracking software (PRTG [16.4.28+](https://www.paessler.com/prtg/history/prtg-16#16.4.28)).

## Hyper-V Isolation

If you wish to run your images on a system that does not match the system the image was built on, you [may be able to do](https://docs.microsoft.com/en-us/virtualization/windowscontainers/deploy-containers/version-compatibility) so using Hyper-V isolation.
Images can be built and deployed using Hyper-V isolation by specifying the `-HyperV` parameter to `New-PrtgBuild` or `New-PrtgContainer` respectively.

1. Install Hyper-V on your Docker server
2. `New-PrtgBuild -HyperV`
3. `New-PrtgContainer -HyperV`

Note: If your Docker server is a virtual machine, you may need to enable [nested virtualization](https://www.settlersoman.com/how-to-installrun-hyper-v-host-as-a-vmnested-on-vsphere-5-or-6/) in order to install Hyper-V