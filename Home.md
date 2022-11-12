# Running an Aleph Zero validator - Security considerations

Disclaimer, this guide is a community version and is not endorsed by the Aleph Zero foundation.

***

In this guide we will set some basic kernel tunables, configure systemd security parameters, basic default drop firewall and remote access security (SSH). During the testnet phase i have experimented with different types of process limitations, this is what i found to be a good initial setup without breaking things. This guide will only act as a guideline, how you implement these settings is under your **own responsibility**. As a side note, this configuration assumes we are in a state where the Aleph Zero node software is exploitable or the server in general, not that we currently face a known issues or that it would happen. We want to limit the impact on the system and the validator in such a scenario, we can not prevent it completely.

 The current setup is tested on Ubuntu 20.04.4 LTS, you can check your own release of Ubuntu by issuing the shell command,

    lsb_release -a

## systemd parameters

Systemd provides a significant number of security features that can be used to isolate services and applications from each other as well as from the underlying operating system. In many cases, systemd provides easy access to the same mechanisms provided by the Linux kernel that are also used to create isolation for Linux containers. Having the ability to provide container-style isolation for traditional applications and services is powerful because it’s now easy to improve the security and isolation of workloads without the operational impact that containers require. We will cover what each parameter does and how to active those for the Aleph Node Service unit.


1. Create your systemd unit file by using your favorite editor or using cat/echo,

        vim /etc/systemd/system/aleph-node-service

2. Adjust the systemd settings to be used for the aleph-node process, you need to **replace the location for your aleph-node startup script** and the user which will run the process. Observe, a general practice is to **not** run any services as root unless you have to, this is because the process does not need to gain any further privileges, you already have root which means you control the server. 
    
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
    RestrictNamespaces=yes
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
    User=chapter9
    ExecStart=/bin/bash /usr/local/bin/aleph-node-start
    StandardOutput=append:/home/chapter9/aleph-data/log.txt
    StandardError=append:/home/chapter9/aleph-data/error_log.txt
    
    [Install]
    WantedBy=multi-user.target

```

3. Issue the command `sudo systemctl daemon-reload && sudo systemctl status aleph-node-service` for the system to index your new service and check it's status.

4. Enable to service to run on boot `sudo systemctl enable aleph-node-service`.

5. Start aleph-node `sudo systemctl start aleph-node-service`.


Since you should never apply any configuration that you do not know the workings of, i will explain the most important configuration lines below.

|**Unit option**| **Description**|
|-----------|------------|
| `RestrictRealtime=yes` | Prevents the service from enabling real-time scheduling policies which could be used to fully exhaust the system CPU (Denial-of-Service Attack).|
|`ProtectKernelTunables=yes` | Kernel variables accessible through /proc/sys, /sys, /proc/sysrq-trigger, /proc/latency_stats, /proc/acpi, /proc/timer_stats, /proc/fs and /proc/irq will be made read-only to all processes of the unit.|
|`ProtectKernelLogs=yes` | Service cannot read from or write to the kernel log ring buffer, we want to deny the possibility for the aleph-node process to extract information, overwrite or tamper with kernel logs. Kernel logs are used for debugging and store information about the system it self. See `dmesg`.|
|`ProtectKernelModules=yes` | Prohibit the service to load Kernel Modules (LKM). This is a mechanism that prohibits the system to load/download additional code to the memory could in worst case be utilized for root-kits.|
|`PrivateUsers=yes` | Securely detach the user and group databases used by the unit from the rest of the system and thus to create an effective sandbox environment.|
|`PrivateDevices=yes` | The process will run in a private file system namespace where /dev is replaced by a minimal version that only includes certain device nodes.|
|`MemoryLimit=54G` | This limits the service to exhaust all available memory, for example, in a DoS attack on aleph-node. This depends on your RAM size and what other processes you have running. In this example the RAM size is 64 Gigabytes which leaves 10 Gigabytes to other processes.|
|`RestrictSUIDSGID=yes` | Any attempts to set the set-user-ID (SUID) or set-group-ID (SGID) bits on files or directories will be denied.|
|`PrivateTmp=yes` | If used /tmp runs in it's own dedicated space. This prohibits the process from reading sensivite tmp data of other processes.|
|`NoNewPrivileges=yes` | Ensures that the service process and all its children can never gain new privileges through execve().|
|`RestrictAddressFamilies=AF_UNIX AF_NETLINK AF_INET` | Only allow certain type of address families to communicate with a socket, i.e we disable the possibility run "exotic" protocols.|
|`LockPersonality=yes` | Prevents the change of the personality settings for the process. The change of personality can enable you, for instance, to emulate 32bit in a 64bit environment i.e. you can run legacy software which opens up an array of vulnerabilities. |
|`ProtectControlGroups`| To be added. |
|`RestrictNamespaces`| To be added. |


***

## Packet Filtering

With the help of IP-Tables we will create firewall which allows only a limited amount of services with a **default deny policy**. It is important to understand that both incoming and outgoing packets will be dropped by default, hence you need to allow the specific services you use. A default deny policy is generally more secure than a default accept policy since you need to have full knowledge of what services to accept, both from and to the server.

For the sake of simplicity we will utilize the UFW application which acts as a front-end to IP-Tables. UFW creates a decent initial rule set and allows to create rules in an intuitive manner.

1. Install the package with 

```
sudo apt -y install ufw
```

2. The firewall should not be active after installation, but just to make sure we do not lock our self out from the server run 

```
sudo ufw disable && sudo ufw status
```

3. Set the firewall to default deny with,

```
sudo ufw default deny forward
sudo ufw default deny outgoing
sudo ufw default deny incoming
```

4. At this stage we only allow a bare minimum for the server to operate,

|**Rule**| **Description**|
|-----------|------------|
| `ufw allow proto tcp from 123.123.123.123 port 22` | Allow SSH which communicates over TCP from a specific IP. You can also allow SSH from any IP, however, it's a standard practice to use so called "jump servers". |
| `ufw allow 30333/tcp` | Allow incoming TCP connections to aleph-node p2p port 30333.|
| `ufw allow out 30333/tcp` | Allow outgoing TCP connections from aleph-node p2p port 30333.|
| `ufw limit ssh comment 'Rate limit for SSH server'` | We set a rate limit on the number of connections/time-period the SSH will allow.|
| `ufw allow out 53/udp` | Allow communication with DNS servers. Communicates over UDP except zone transfers and DNSSEC which uses TCP.|
| `ufw allow out 80/tcp` | Allow outgoing TCP connections for HTTP. This is mainly for fetching security updates via packet manager.|
| `ufw allow out 443/tcp` | Allow outgoing TCP connections for HTTPS. This is mainly used for fetching security updates via packet manager and GIT.|
| `ufw allow out 123/udp`| Allow outgoing UDP connections for NTP/Time synchronization.|

A complete easy-to-copy rule-set would then be,

**Replace 123.123.123.123 with your own IP from where you will use SSH. Use the IPv4 address from [https://whatismyipaddress.com/](https://whatismyipaddress.com/) if you want to SSH from the location you are situated currently.**

```
sudo ufw allow proto tcp from 123.123.123.123 port 22
sudo ufw allow 30333/tcp
sudo ufw allow 30343/tcp
sudo ufw allow out 30333/tcp
sudo ufw allow out 30343/tcp
sudo ufw limit ssh comment 'Rate limit for SSH server'
sudo ufw allow out 53/udp
sudo ufw allow out 80/tcp
sudo ufw allow out 443/tcp
sudo ufw allow out 123/udp
```

Check that the rules has been applied with,

`sudo ufw status numbered`

And finally apply the rule set,

`sudo ufw enable`

The issue here is that we do not allow outgoing ICMP. ICMP echo-request can be useful for debugging your connection. In the case you want to be able to do traceroute -I $host or ping $host i suggest you to add a temporary rule. This is generally a good idea since we want to prohibit malicious use of the server in case of a breach.

***
## Kernel Tuning

The Linux kernel offers security features which is not enabled per default. Further more, there are functionality that we want to turn off completely on an Aleph Zero validator. This is a pretty straight forward process and there is not much to configure.

sysctl can enable some of the settings at runtime, i.e. you do not need to reboot the server. However, you need to make the rules persistent so that they are enabled on boot. This command creates a backup of the old configuration and create a new one,

Note: **As you see we disable IPv6**. It does so happen that UFW by default adds IPv6 rules if you do not explicit specify IPv4. However, it is considered best practice to disable IPv6 if you are not using the protocol. The idea behind this is that the weakest link is "user error" i.e. some may forget to reflect their IPv4 firewall rules for IPv6 since a service might listen on both IPv4 and IPv6. There is a minimal chance that your ISP only offers IPv6, **you need to check this before applying the configuration below**.

```
sudo cp /etc/sysctl.conf /etc/sysctl.conf.backup && cat <<EOF |sudo tee /etc/sysctl.conf 
net.ipv4.conf.default.rp_filter=1
net.ipv4.conf.all.rp_filter=1
net.ipv4.conf.all.log_martians = 1
net.ipv6.conf.all.disable_ipv6 = 1
net.ipv6.conf.default.disable_ipv6 = 1
net.ipv6.conf.lo.disable_ipv6 = 1
net.ipv4.tcp_syncookies = 1
net.ipv4.tcp_synack_retries = 5
net.ipv4.icmp_ignore_bogus_error_responses = 1
net.ipv4.conf.all.accept_source_route = 0
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.default.send_redirects = 0
EOF
```

To activate them on runtime (without a reboot) run,

`sudo sysctl --system`

comment: to be explained further.

***

## Remote access - SSH

There exists a couple of different mechanisms that allows authentication against an SSH-server, password and the use of public-keys. Public-keys is usually considered to be the safer approach, partly because you do not have to transmit the private key, hence protects against a MITM-attack or the possibility of a backdoored SSH-server where the attaacker logs passwords or a simple brute-force attack (almost impossible to brute force a 128 bit key with random characters).


The the procedure is quite simple,

1. Check that you don't have any private keys stored locally that may be overwritten, `ls -l .ssh/`, if the directory is missing or is empty we can proceed to the next step. Note, **the following commands should not be run on the server**, rather on a secure host since we will generate the private key in the next step.

2. `ssh-keygen -t ed25519 -C "test@mail.com"`

When prompted where to save the keys (public and private) you can use the default path. Use a password to protect the private key. You should now have two keys where *.pub is the public. The public key is safe to transfer anywhere and this is the one we will copy to the server where we want remote access.

3. To copy the public key, run `ssh-copy-id remote-username@remote-ip`. The first time you will be prompted for the password of the remote user, after this you will be prompted every time you will decrypt the private key. This is since it's stored encrypted on your secure host. You can however cache the password locally, but this is not something that is recommended.

4. Try to run SSH against the server, if you can successfully login without password authentication, we can disable password authentication on the SSH-server. Edit your /etc/ssh/sshd_config manually with your favorite editor or run `sudo sed -i 's/PasswordAuthentication yes/PasswordAuthentication no/' /etc/ssh/sshd_config`. If you choose the last method, check that PasswordAuthentication is set to NO `sudo grep PasswordAuthentication /etc/ssh/sshd_config`. For the changes to take effect, run `sudo systemctl reload sshd.service`.
