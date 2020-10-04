Creating Docker containers with PrtgDocker simple process that can be achieved as follows

1. Create a Windows Server 2019 LTSC (1809, 17763.864)
2. [[Install Docker]]
3. Clone the PrtgDocker repo to your computer
4. Provide a copy or specify the path to the PRTG installers you'd like to process
5. Run `New-PrtgBuild` to create an *image* encapsulating the PRTG installation you'd like to run
6. Run `New-PrtgContainer` to create a *container* out of your previously created *image* that actually runs the instance of PRTG

```powershell
git clone https://github.com/lordmilko/PrtgDocker

cd PrtgDocker
build.cmd

New-PrtgBuild -Path C:\Installer
New-PrtgContainer
```

When attempting to containerize the PRTG Core Server, it is important to note that the Docker host that is building the image must be assigned at least 6gb RAM. PRTG automatically installs the 64-bit version of the PRTG Core Server when it detects you have at least 6gb RAM, which is required due to the use of the Themida anti-cracking software in PRTG 16.4.28+, which causes any 32-bit executables protected with this software to crash inside of a container. As of writing, PRTG Remote Probes do not use Themida, and only come in 32-bit versions, so the amount of RAM assigned to the server when building probes is irrelevant.

Images you've built with `New-PrtgBuild` can easily be identified via `Get-PrtgImage`, which provides a lightweight wrapper around `docker image ls` allowing you to use PowerShell magic to quickly identify images of interest

```powershell
# Identify all PRTG Core Server images built for PRTG 20.x
Get-PrtgImage 20*

# Identify all PRTG Probe images built with New-PrtgBuild -Probe
Get-PrtgImage -Repository prtgprobe
```

For more information about the various options available when creating PRTG Server Cores and Probes, please see the relevant sections for each

* [[Server]]
* [[Probe]]