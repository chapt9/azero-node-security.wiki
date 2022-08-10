# Running an Aleph Zero validator - Security considerations

Disclaimer, this guide is a community version and is not endorsed by the Aleph Zero foundation.

***

In this guide we will set some basic kernel tunables, configure systemd security parameters and a basic default drop firewall. The current setup is tested on Ubuntu 20.04.4 LTS, you can check your own release of Ubuntu by issuing the shell command,

    lsb_release -a

## systemd parameters

systemd allows you to specify certain rules for running processes and in our case aleph-node binary in particular. We will go through what each parameter  does and how to active those within the Aleph node service unit. During the testnet phase i have experimented with different types of process permissions, this is what i found to be a good initial setup. However, there are a few limitations on what we can control

1. Create you systemd unit file by using your favorite editor or using cat/echo,

        vim /etc/systemd/system/aleph-node-service

2. Adjust the systemd settings to be used for the aleph-node process, you need to replace the location for your aleph-node startup script and the user for which will run the process. Observe, a general practice is to not run any services as root unless you have to.
    
```
    [Unit]
    Description=Aleph Node Service
    After=network.target
    StartLimitIntervalSec=1
    
    [Service]
    DevicePolicy=closed
    RestrictRealtime=yes
    ProtectControlGroups=yes
    ProtectKernelTunables=yes
    ProtectKernelLogs=yes
    ProtectKernelModules=yes
    RestrictNamespaces=true
    PrivateUsers=yes
    PrivateDevices=yes
    ProtectClock=yes
    MemoryLimit=54G
    ProtectSystem=full
    PrivateTmp=yes
    NoNewPrivileges=yes
    RestrictAddressFamilies=AF_UNIX AF_NETLINK AF_INET
    ProtectHostname=yes
    RestrictSUIDSGID=yes
    LockPersonality=yes
    Type=simple
    Restart=always
    RestartSec=1
    User=jb
    ExecStart=/bin/bash /usr/local/bin/aleph-node-start
    StandardOutput=append:/home/jb/aleph-data/log.txt
    StandardError=append:/home/jb/aleph-data/error_log.txt
    
    [Install]
    WantedBy=multi-user.target

```


Since you should never apply any configuration that you do not know the workings of i will explain each configuration line below.

`RestrictRealtime=true` - Prevents the service from enabling realtime scheduling policies, which could be used to fully occupy the system (Denial-of-Service Attack).

`ProtectKernelTunables=true` - Kernel variables accessible through /proc/sys, /sys, /proc/sysrq-trigger, /proc/latency_stats, /proc/acpi, /proc/timer_stats, /proc/fs and /proc/irq will be made read-only to all processes of the unit. Usually, tunable kernel variables should only be written at boot-time, with the sysctl mechanism. Almost no services need to write to these at runtime, and we do not want aleph-node to be able to adjust these either.

offers the ability to manage services under the user's control with a per-user systemd instance, enabling them to start, stop, enable, and disable their own user units.

`ProtectKernelLogs=true` - Service cannot read from or write to the kernel log ring buffer, we want to deny the possibility for the aleph-node process to extract information, overwrite or tamper with kernel logs. Kernel logs are used for debugging and store information about the system it self. See `dmesg`. 

`ProtectKernelModules=true`- Prohibit the service to load any kernel modules. Masks /usr/lib/modules from the application.

`PrivateUsers=true` - Securely detach the user and group databases used by the unit from the rest of the system, and thus to create an effective sandbox environment. All files, directories, processes, IPC objects and other resources owned by users/groups not equaling "root" or the unit's own will stay visible from within the unit but appear owned by the "nobody" user and group. If this mode is enabled, all unit processes are run without privileges in the host user namespace.

`PrivateDevices=yes` - The processes run for the service will run in a private file system namespace where /dev is replaced by a minimal version that only includes certain device nodes.

`ProtectClock=yes` - The process is not allow to adjust system clock.

`MemoryLimit=54G` - This limits the service to exhaust all available memory, for example, in a DoS attack on aleph-node. Adjust this setting to your self, this depends on your RAM size and what other processes you have running. In this example the RAM size is 64 Gigabytes which leaves 10 Gigabytes to other processes.

`RestrictSUIDSGID=yes` - Any attempts to set the set-user-ID (SUID) or set-group-ID (SGID) bits on files or directories will be denied.

`PrivateTmp=yes` - If used /tmp runs in it's own dedicated space.

`NoNewPrivileges=yes` - Ensures that the service process and all its children can never gain new privileges through execve().

`RestrictAddressFamilies=AF_UNIX AF_NETLINK AF_INET` - Only allow certain type of address families to communicate with a socket.

`ProtectHostname=yes` - Prevent services from modifying hostname information.

`LockPersonality=yes` - Prevents the change of the personality settings for this process.



