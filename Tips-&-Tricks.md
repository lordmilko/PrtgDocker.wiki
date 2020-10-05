*PrtgDocker* enables sysadmins that may not have any experience with Docker to containerize their PRTG systems without necessarily having to worry about understanding the basics of the Docker CLI. A side effect of this however is that
a. when something goes wrong, you have no idea what to do, which ties in with
b. Docker for Windows has a *lot* of problems that don't exist on other platforms (which ties in with the above)

## Restart Policy

By default *PrtgDocker* sets the *restart policy* of PRTG docker containers to `--restart always`. This has been confirmed to work on both Server 2016 and Server 2019. In some cases however the policy will fail to work if you've installed something on your system that messed with the default networking (potentially Hyper-V?). In this case you will need to either identify and resolve the direct cause of the issue, configure automatic startup for your containers via the use of a Scheduled Task that executes a startup script (`docker start <name>`) or build a new server that does not have this issue