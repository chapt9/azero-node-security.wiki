# Running an Aleph Zero validator - Security considerations

Disclaimer, this guide is a community version and is not endorsed by the Aleph Zero foundation.

***

In this guide we will set some basic kernel tunables, configure systemd security parameters and a basic default drop firewall. The current setup is tested on Ubuntu 20.04.4 LTS, you can check your own release of Ubuntu by issuing the shell command,

    lsb_release -a

## systemd parameters

systemd allows you to specify certain rules for running processes and in our case aleph-node binary in particular. We will go through what each parameter  does and how to active those within the Aleph validator service unit. During the testnet phase i have experimented with different types of process permissions, this is what i found to be a good initial setup.

1. Create you systemd unit file by using your favorite editor or using cat/echo. 

    vim /etc/systemd/system/aleph-validator-service

2. Specify the different settings to be used for the aleph-node process. You need to replace the location for you aleph-node startup script and the user which you will use to run the process. Observe, a general practice is to not run any services as root unless you have to.
