Creating Docker containers with PrtgDocker is a four step process

1. Clone the PrtgDocker repo to your computer
2. Provide a copy or specify the path to the PRTG installers you'd like to process
3. Run `New-PrtgBuild` to create an *image* encapsulating the PRTG installation you'd like to run
4. Run `New-PrtgContainer` to create a *container* out of your previously created *image* that actually runs the instance of PRTG

```powershell
git clone https://github.com/lordmilko/PrtgDocker

cd PrtgDocker
build.cmd

New-PrtgBuild -Path C:\Installer
New-PrtgContainer
```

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