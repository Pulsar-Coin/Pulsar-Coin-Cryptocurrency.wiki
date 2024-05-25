# &#x2692; Purpose

> [!NOTE]
> * This guide assumes that you already have an active account with [Hiveon](https://hiveon.com?ref=212165).
> * This guide reflects the independent and experimental work of one team member, Toe.

For those interested in expanding and supporting the Pulsar Network, HiveOS provides one avenue of remote managing a Pulsar Node. Because HiveOS is based on Ubuntu Linux, **pulsard** -- a headless, non-GUI, version of Pulsar -- will be used from the command line. While it is indeed possible to activate Pulsar's PoS mechanism on a HiveOS installation, it is not recommended to do so out of an abundance of security and for the fact that the wallet's performance degrades when mining activities occur on the same computer hosting the Pulsar wallet program. That being said, running a Pulsar Node without a wallet balance on a HiveOS installation hosted at different locations can strengthen, support, and expand the Pulsar Network.

>[!WARNING]
> * You are responsible for knowing how to use the commands found in this guide.
> * It is recommended to use the guide in a test environment first.

***

# &#x1F514; Preparations

* Configure the BIOS to "Power On" after a power loss on the computer hosting HiveOS.
* Configure a [smart-plug](https://www.amazon.com/s?k=Smart+Plug) to control remote power cycling of the computer hosting HiveOS.
* > If you intend on placing this HiveOS machine in a remote location, such as a friend's or family member's house in a different city/state, you will need to figure out how to provision the smart-plug to work with your phone. In this manner, you will not need to ask another person to power cycle the machine should that be needed. In my experience, I find that it is easier to ship a pre-provisioned machine (along with a smart-plug, ethernet cable, and a power cord) to someone and simply ask them to plug it in. Afterall, we do not want to be a nuisance to those kind enough to host our machines.
* Download a HiveOS image to the provisioning computer:
* &ensp; a. **Stable** -- Ubuntu 18.04.6 LTS: [HiveOS 0.6-222-stable@230512](https://download.hiveos.farm/history/hiveos-0.6-222-stable@230512.img.xz); or
* &ensp; b. **Beta** -- Ubuntu 20.04.6 LTS: [HiveOS 0.6-225-beta@240131](https://download.hiveos.farm/history/hiveos-0.6-225-beta@240131.img.xz).
* > While it is possible to change the image after installation, doing so will wipe the drive and the Pulsar Node will have to be reinstalled from scratch. <br/> Check the [Hive Downloads Page](https://download.hiveos.farm/) to verify the latest Stable/Beta image.
* On the provisioning computer that downloaded the HiveOS image, use [Rufus](https://rufus.ie/en/) or [Etcher](https://etcher.balena.io/#download-etcher) to write the HiveOS image to a NVMe drive that will be placed inside the computer hosting HiveOS.
* Once the HiveOS image has been written to the NVMe drive, remember also to create the `rig.conf` file on it and be sure to include your unique farm hash in the `rig.conf` file.
* Place the finalized NVMe drive into the computer hosting HiveOS and boot it up.
* Confirm that the new machine appears in your HiveOS Farm.

***

# &#x1F4A1; Worker Name & Settings

![HiveOS Change Worker Name](https://i.imgur.com/k1GJ3bcl.png)

* After booting the new machine in your HiveOS Farm, a new worker will be created.
* Click on the worker name that appears in the farm.
* Click settings.
* Rename the worker to something meaningful for easy identification. 
> For example, I name my workers with the following scheme: <u>pn-XX-YYYY-ZZ-NN</u>  <br/>
> &ensp; "pn" = Pulsar Node <br/>
> &ensp; "XX" = State abbreviation where the computer is hosted. <br/>
> &ensp; "YYYY" = City name where the computer is hosted. <br/>
> &ensp; "ZZ" = Initials of the person hosting the machine. <br/>
> &ensp; "NN" = Computer number. <br/><br/>
> So, if "Joe Smith" was hosting 1 machine in Phoenix, Arizona, the worker name would be: **pn-AZ-Phoenix-JS-01**

![HiveOS PowerCycle on Reboot](https://i.imgur.com/sEUI8Scl.png)

* While still in the worker's settings, scrolling down reveals more options.
* After reading the HiveOS forum, many people choose to enable "Power Cycle". 
* > When this option is enabled, all reboots will be performed as shutdown & boot in 30s.
* If you want to prevent anyone local access to the HiveOS machine, you may Turn ON the Login Screen. 
* > Turning this option ON will block access to the local console. A login/password pair is necessary to access the local console.

***

# &#x1F4D6; HiveOS Remote Access

![HiveOS Remote Access](https://i.imgur.com/L7ZI7ef.png)

* To access the command line interface (CLI) of the worker, click on the "Remote Access" icon located at the top of the screen. 
* A drop-down menu will appear. Click on `Hive Shell Start`.

![HiveOS Remote Access Hive Shell Start](https://i.imgur.com/JgeQ2qa.png)

* After a few seconds, "Hive Shell" will appear. Click on the link arrow next to "Hive Shell" and a console window will appear.

![HiveOS Command Line Interface CLI](https://i.imgur.com/D4vrg80.png)

## &#x1F440; Commands

`1. Ubuntu Version`

```
:/# lsb_release -a
```

`2. Preparation`
<br/>PREPARE ALL VERSIONS OF HIVEOS FOR THE PULSAR BINARY

```
:/# disk-expand
:/# sudo apt-get update -y && sudo apt-get upgrade -y && sudo apt-get install -y libboost-all-dev libminiupnpc-dev libevent-dev libzmq5
:/# reboot
:/# cd / && sudo mkdir .pulsar && sudo chmod +x .pulsar && cd .pulsar
```

`3a. Pulsar Binary: if (lsb_release -a == Ubuntu 18.04.6 LTS) then:`
<br/>PULSAR BINARY USED DEPENDS ON HIVEOS UBUNTU VERSION RUNNING

```
:/# sudo wget https://github.com/Pulsar-Coin/Pulsar-Coin-Cryptocurrency/releases/download/v1.1.6/Pulsar-1.1.6.2-Ubuntu_18.tar.gz && tar xvf Pulsar-1.1.6.2-Ubuntu_18.tar.gz && rm -f Pulsar-1.1.6.2-Ubuntu_18.tar.gz && sudo chmod +x pulsar*
```

`3b. Pulsar Binary: elseif (lsb_release -a == Ubuntu 20.04.6 LTS) then:`
<br/>PULSAR BINARY USED DEPENDS ON HIVEOS UBUNTU VERSION RUNNING

```
:/# sudo wget https://github.com/Pulsar-Coin/Pulsar-Coin-Cryptocurrency/releases/download/v1.1.6/Pulsar-1.1.6.2-x86_64-linux.tar.gz && tar xvf Pulsar-1.1.6.2-x86_64-linux.tar.gz && rm -f Pulsar-1.1.6.2-x86_64-linux.tar.gz && sudo chmod +x pulsar*
``` 

`4. Obtain Latest Blocks & Chainstate`
<br/>REPLACE YYYY-MM-DD IN BLOCKS_CHAINSTATE FILENAME TO REFLECT LATEST VERSION AVAILABLE ON PULSAR GITHUB

```
:/# sudo wget https://github.com/Pulsar-Coin/Pulsar-Coin-Cryptocurrency/releases/download/v1.1.6/blocks_chainstate_YYYY-MM-DD.zip && unzip blocks_chainstate_YYYY-MM-DD.zip && rm -f blocks_chainstate_YYYY-MM-DD.zip
```

`5. Create /.pulsar/pulsar.conf`

```
:/# sudo nano /.pulsar/pulsar.conf
```

`5a. Content of pulsar.conf:`

```
# Pulsar Coin Configuration

daemon=1
# set 'dbcache' to 50% of system ram in MB. Ex: 32GB
dbcache=32768
debugexclude=1
disablewallet=1
listen=1
maxconnections=150
port=5995
rpcallowip=127.0.0.1
rpcallowip=127.0.0.1
rpcpassword=password
rpcport=5996
rpcuser=username
server=1
staking=0
upnp=1
```

`6. Auto-Start pulsard after a reboot`

```
:/# sudo nano /etc/rc.local
```

`6a. Content of rc.local:`

```
#!/bin/bash
##!/bin/sh -e
#
# rc.local
#
# This script is executed at the end of each multiuser runlevel.
# Make sure that the script will "exit 0" on success or any other
# value on error.
#
# In order to enable or disable this script just change the execution
# bits.
#
# By default this script does nothing.

/.pulsar/pulsard -datadir=/.pulsar/ -conf=/.pulsar/pulsar.conf
 
exit 0
```

`6b. Update permission on rc.local`

```
:/# sudo chmod +x /etc/rc.local
```

`7. Gently close pulsard during a shutdown (rc0.d)`

```
:/# sudo nano /etc/rc0.d/K01pulsar
```

`7a. Content of K01pulsar`

```
#!/bin/bash
/.pulsar/pulsar-cli stop
```

`7b. Update permission on K01pulsar`

```
:/# sudo chmod +x /etc/rc0.d/K01pulsar
```

`8. Gently close pulsard during a reboot (rc6.d)`

```
:/# sudo nano /etc/rc6.d/K01pulsar
```

`8a. Content of K01pulsar`

```
#!/bin/bash
/.pulsar/pulsar-cli stop
```

`8b. Update permission on K01pulsar`

```
:/# sudo chmod +x /etc/rc6.d/K01pulsar
```