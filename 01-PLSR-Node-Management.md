# Desktop Wallet: OS
`The PLSR wallet will run on both Windows and Linux.`

The PLSR Desktop Wallet software runs on both Windows and Linux operating systems. Depending on the user's comfort and familiarity with the computer's chosen operating system, users might prefer one operating system over the other. However, since Microsoft Windows requires paid activation and oftens needs to reboot to install the latest Windows Updates, many in the Pulsar community run their wallet installation on the latest version of some flavor of Linux: [Lubuntu](https://lubuntu.me/), [Linux Lite](https://www.linuxliteos.com/download.php), [Linux Mint](https://linuxmint.com/), or [Ubuntu](https://ubuntu.com/download/desktop) to name a few. 

Since choosing any particular Linux variant depends on many factors, such as OS resource requirements and support, we recommend that each user conduct their own research when it comes to picking a Linux flavor/variant. With that being said, many users run the Pulsar Wallet on [Linux Lite](https://www.linuxliteos.com/download.php) on dedicated machines in their homelab.

`Linux Lite Minimum Computer Requirements`
* 1 Ghz processor
* 768mb ram
* 8gb HDD/SD
* VGA Screen capable of 1024x768 resolution
* DVD drive or USB port for the ISO image

`Linux Lite Preferred Computer Requirements`
* 1.5 Ghz processor+
* 1024 ram+
* 20gb HDD/SSD+
* VGA, DVI or HDMI screen capable of 1366x768 resolution
* DVD drive or USB port for the ISO image

> [!NOTE]
> * Many Linux variants offer a graphical user interface ("GUI") experience similar to Windows.
> * PLSR specific files such as `wallet.dat`, `pulsar.conf`, and the files in the `blocks` and `chainstate` folders work seamlessly between both Windows and Linux. 

***

# Desktop Wallet: VM
`The PLSR wallet can run on a VM for both Windows and Linux.`

_This section concerning Virtual Machine ("VM") platforms is intended for awarenesss and informational purposes. Use of a VM platform is not an offical recommendation as providing support for VM configurations is beyond the scope of this guide._

A Virtual Machine ("VM") operates as a digital computing resource, employing software to execute programs and deploy applications, rather than relying on a physical computer. It allows multiple virtual "guest" machines to operate on a single physical "host" machine. Each VM operates independently, with its own operating system, distinct and separate from other VMs hosted on the same physical machine.

[Proxmox](https://www.proxmox.com/en/) can be undersood as an independent operating system that deploys VMs either on a single physical machine or on a cluster of networked physical machines. Proxmox can be downloaded and implemented entirely for free, without any charges. However, acquiring a subscription provides an additional layer of stability for any node utilized in a production setting. 

Proxmox is first installed on all physical machines in a local area network. When multiple physical machines running Proxmox are on the same local area network, Proxmox allows each individual machine to join a cluster -- which enables the user to manage each machine in the cluster through a single user interface accessible via a web browser. The VMs hosting the Pulsar desktop wallet operating under the umbrella of Proxmox usually run, but are not limited to, [Lubuntu](https://lubuntu.me/) or [Linux Lite](https://www.linuxliteos.com/download.php).

We recommend that interested users watch [Proxmox YouTube videos](https://www.youtube.com/results?search_query=Proxmox) and conduct [internet searches for Proxmox](https://www.google.com/search?q=proxmox) to become acquainted with this particular virtual environment. Users find that installing Proxmox as their primary operating system comes with benefits that other versions of Linux cannot provide. 

![Running a Pulsar Coin Node in Proxmox](https://i.imgur.com/MKlvQVbl.png)

> [!TIP]
> * Installing distinct and separate wallets in distinct and separate VM environments is a good security practice.
> * Example: Coin X Wallet &#8594; `VM1`. Coin Y Wallet &#8594; `VM2`. Coin Z Wallet &#8594; `VM3`. Each wallet operates in its own VM.

> [!NOTE]
> * The Pulsar wallet requires ~8GB of RAM.
> * Each Linux distro has different resource requirements in addition to the wallet's resource requirements.

***

# Hardware & Network
`The PLSR wallet runs best on its own dedicated computer hardware.`

> [!WARNING]
> * Mining on the same computer system that also hosts the Pulsar wallet decreases the wallet's performance.

There are three main reasons to install the PLSR wallet on dedicated computer hardware: 
* <code>&#8593;</code> better security; 
* <code>&#8593;</code> better performance; and 
* <code>&#8593;</code> better granular control.

While it is not necessary to use dedicated hardware to host the PLSR wallet, there are certainly advantages of doing so especially when considering PLSR's faster blocktimes.

> [!TIP]
> * Users often re-purpose older computer hardware and install the [Linux Lite](https://www.linuxliteos.com/download.php) Linux OS or they find deals for computer hardware on popular ecommerce websites within their budget. Some users gravitate toward using MiniPCs -- due to their smaller physical size footprint and overall lower power requirement.
> * Users often install an Uninterruptible Power Supply (UPS) to support their modem, network switch or router, and the computer hosting the PLSR wallet from temporary power outages.

`Hardware recommendations:`
* &#x2705; 4+ CPU Cores;
* &#x2705; 16+ GB Ram; and
* &#x2705; 20+ GB SSD/NVMe;

`Ideal hardware/network recommendations:`
* &#x2705; A dedicated computer running a **newer faster** multi-core processor, **newer faster** ram, and **newer faster** NVMe storage;
* &#x2705; Dedicated External Static IP address assigned by ISP;
* &#x2705; Dedicated Local Area Network (LAN) Static IP address from router; and
* &#x2705; Allow and Forward Port 5995 (TCP) in the firewall/router to the computer hosting the wallet.

&#x1F5A5; `MiniPC Example`
* MINISFORUM (Venus Series) UM773 Lite, Barebones.
* Equipped with the AMD Ryzen 7 7735HS processor, 8 Cores/16 Threads, base clock of 3.2 GHz, Up to 4.75GHz, Based on the RDNA 2 architecture.
* Crucial RAM 64GB Kit (2x32GB) DDR5 4800MT/s CL40 Laptop Memory - CT2K32G48C40S5.
* Crucial T500 2TB Gen4 NVMe M.2 Internal Gaming SSD, Up to 7400MB/s, Laptop & Desktop Compatible - CT2000T500SSD8.

Using the PLSR desktop wallet means installing and running the wallet on your own hardware/network. As such, not only will the computer's hardware affect the wallet's performance but also running the desktop wallet in your own environment means that you are 100% responsible for maintaining the wallet's security, OS environment, and network settings. In addition, running the PLSR Desktop wallet means that you must keep up with and install mandatory PLSR wallet updates and version upgrades as they are made available.

> [!TIP]
> * Follow [Pulsar Coin Social Media](https://linktr.ee/teampulsarcoin) accounts for the latest news.
> * Latest Version: [Pulsar Coin ("PLSR") Desktop Wallet](https://github.com/Pulsar-Coin/Pulsar-Coin-Cryptocurrency/releases)

> [!CAUTION]
> * Failure to update PLSR wallet software in a timely manner might result in being "left behind" on an older version of the blockchain after a fork. As a consequence of remaining on the incorrect blockchain, proof-of-stake ("PoS") earnings on the "old" blockchain will not carry over to the "new" blockchain. 

***

# PLSR Node Types

In the Pulsar Coin ("PLSR") Ecosystem, nodes are desktop installations of the PLSR wallet software that interact with each other, forming the PLSR Network. Different types of nodes, such as `Seed Nodes`, `Master Nodes`, `Full Nodes`, `Light Nodes`, and `Obsolete Nodes`, exist based on variations in wallet program configurations and network setups.

## PLSR Node Type Descriptions

* `Seed Node`: Pre-programmed in the source code.
* `Master Node`: Utilizes high-end hardware and requires a 1,000,000 PLSR provisioning investment.
* `Full Node`: Contains a complete copy of the latest blockchain.
* `Light Node`: Contains a partial copy of the latest blockchain.
* `Obsolete Node`: Runs an outdated wallet software version; blockchain files do not sync with a majority of peers.

# PLSR Node States

Node states reflect the status of a wallet installation's communication protocol and network configuration, distinguishing between using the latest or older communication protocols and whether router/firewall configurations allow specific port communication. `Latest` and `Open` states indicate up-to-date software and proper network configuration, while `Outdated` and `Closed` suggest older software versions or misconfigured network settings, respectively.

## PLSR Node State Descriptions

* `Latest`: Wallet installation utilizes the latest communication protocol.
* `Outdated`: Wallet installation does not use the latest communication protocol.
* `Open`: User has properly configured their router/firewall to forward port 5995 (TCP) to the LAN address of their wallet installation.
* `Closed`: User has not properly configured their router/firewall to forward port 5995 (TCP) to the LAN address of their wallet installation.
 
***

## Open vs. Closed Node States
### &#x1F5A7; Port 5995 (TCP) Open

`Open`
* OPEN nodes contribute to the decentralization of the PLSR network and facilitate the transmission of transactions on the PLSR blockchain. There are two requirements for a PLSR desktop wallet to reflect an "open" status: (1.) the user must "open" port 5995 (TCP) in their firewall/router settings, and once opened, (2.) the user must assign a destination LAN IP address of the 5995 traffic. (Simply opening port 5995 in the router is necessary but insufficient until the user tells the traffic where to go from the router.) The destination LAN IP address in the router's settings must reflect the internal network IP of the computer hosting the user's PLSR desktop wallet.

> [!TIP]
> * After firewall and router modifications, use the Pulsar wallet itself to confirm inbound traffic.
> * Open the Pulsar wallet and click the `Help` button and then `Debug window` from the drop-down menu.
> * The `Debug Window` will open.
> * Click the `Information` tab and look for `Number of connections`.
> * If `IN >= 1` then Port 5995 is &#x2705; OPEN.
> * If `IN = 0` then Port 5995 is &#x274C; CLOSED.
> <br><br>![How to know if my Pulsar wallet allows incoming connections on port 5995](https://i.imgur.com/f9NGSKdl.png)

`pulsar.conf`

* Editing the `pulsar.conf` file is reserved for advanced users and for special network configurations. There is no need to modify it unless there is a demonstrable need to do so. However, restarting the desktop wallet program after cleaning the `pulsar.conf` file might help certain users allow inbound connections.

```
# pulsar.conf

rpcuser=username
rpcpassword=password
server=1
listen=1
daemon=1
port=5995
rpcport=5996
rpcbind=127.0.0.1
rpcallowip=127.0.0.1
```

> [!TIP]
> * In the router's settings, a DHCP static address associated with the computer's network MAC address hosting the Pulsar desktop wallet is recommended for traffic associated with port 5995 (TCP).

### &#x1F4BB; Port 5995 (TCP) Closed
`Closed`
* CLOSED nodes, on the other hand, are not configured to allow communication originating from other nodes. Closed nodes themselves will, however, communicate to other nodes that have successfully opened and configured port 5995 (TCP) on the destination desktop wallet. But CLOSED nodes will not accept traffic from other peers in the network.

***

## Seed Nodes
`Written in the PLSR wallet source code.`

Seed nodes do not spawn through any user action or configuration. Rather, seed nodes are hard coded by wallet developers and are defined in the wallet's source code. 

> [!TIP]
> * Newer versions of the PLSR desktop wallet software might include updates/changes to the list of PLSR seed nodes. 

Seed nodes can be understood as "trusted" up-to-date sources that distribute the peerlist and other blockchain transaction information to all connecting nodes, including to other seed nodes. Because of their vital role in the PLSR network, seed nodes demonstrate high reliable up time and allow/open/forward port 5995 (TCP) to the machine running the desktop wallet software on the local area network. Seed nodes often use VPS/dedicated hardware, a static dedicated external IP address, multi-core processors, an abundance of RAM, high capacity fast NVMe storage, and wider bandwidth.

`Seed Node Communication Behavior:`

> [!IMPORTANT]
> * SEED NODES must allow connections originating from all other node types. 
> * SEED NODES must configure & allow port 5995 (TCP) to their local pulsar coin installation.
> * SEED NODES will &#x2192; &#x2705; connect to other node types that allow/open/forward port 5995 (TCP) in the destination ENV.
> * SEED NODES will &#x2192; &#x274C; auto-DISCONNECT/REJECT obsolete nodes.

***

## Master Nodes
`IN DEVELOPMENT.`

Master nodes will offer another layer of consensus and security to the PLSR network -- from 3x consensus to 4x consensus. The PLSR blockchain already achieves 3x consensus through its proof-of-work ("PoW") Curvehash, PoW MinotaurX, and proof-of-stake ("PoS") mechanisms. Master nodes will add the proof-of-service ("PoSe") 4x consensus method after proper configuration, after meeting minimum hardware/network requirements and after investing 1,000,000 PLSR (1M) for activation and provisioning.

`Similiarities to Seed Nodes:`
* Similar to seed node hardware/network requirements, each master node requires high up time reliability, the use of VPS/dedicated hardware, a _static_ and _dedicated_ external IP address, allow/open/forward port 5995 (TCP) to the machine running the desktop wallet software, multi-core processors (4+ CPU cores), an abundance of RAM (8+ GB), and high capacity fast SSD/NVMe storage (20+ GB). 

`Differences from Seed Nodes:`
* Unlike seed nodes, master node IP/DNS addresses are not programmed into the wallet's source code. And unlike most types of nodes, master nodes do not use the `wallet.dat` file to store transactions. Rather, master nodes are provisioned by another node type under the user's control and the masternode runs on different hardware separate from the provisioning wallet. In exchange for reliable master node security services, master nodes earn a portion of the daily blockchain emission.

`Master Node Communication Behavior:`

> [!IMPORTANT]
> * MASTER NODES must allow connections originating from all other node types. 
> * MASTER NODES must configure & allow port 5995 (TCP) to their local pulsar coin installation.
> * MASTER NODES will &#x2192; &#x2705; connect to other node types that allow/open/forward port 5995 (TCP) in the destination ENV.
> * MASTER NODES will &#x2192; &#x274C; auto-DISCONNECT/REJECT obsolete nodes.

***

## Full Nodes
`BEST: FULL Blockchain Storage.`

In order to be considered as a "full node," the PLSR wallet installation possess a full and up-to-date copy of the PLSR blockchain. 

Since each full node maintains a full copy of the PLSR blockchain, security is enhanced for all connected peers across the network in a trustless fashion.

`Full Node Communication Behavior:`

> [!IMPORTANT]
> * FULL NODES ~~must~~ can allow connections originating from all other node types. 
> * If FULL NODE allows 5995 (TCP), then FULL NODE state = &#x2705; OPEN.
> * If FULL NODE disallows 5995 (TCP), then FULL NODE state = &#x274C; CLOSED.
> * FULL NODES will &#x2192; &#x2705; connect to other node types that allow/open/forward port 5995 (TCP) in the destination ENV.
> * FULL NODES will &#x2192; &#x274C; auto-DISCONNECT/REJECT obsolete nodes.

***

## Light Nodes
`BETTER: PARTIAL Blockchain Stoage.`

A light node does not possess a full copy of the PLSR blockchain. Rather, a light node only saves and distributes the latest blocks to connected peers. 

Light nodes rely on and inherently trust the full version of the blockchain kept on seed nodes, master nodes, and full nodes.

`Light Node Communication Behavior:`

> [!IMPORTANT]
> * LIGHT NODES ~~must~~ can allow connections originating from all other node types. 
> * If LIGHT NODE allows 5995 (TCP), then LIGHT NODE state = &#x2705; OPEN.
> * If LIGHT NODE disallows 5995 (TCP), then LIGHT NODE state = &#x274C; CLOSED.
> * LIGHT NODES will &#x2192; &#x2705; connect to other node types that allow/open/forward port 5995 (TCP) in the destination ENV.
> * LIGHT NODES will &#x2192; &#x274C; auto-DISCONNECT/REJECT obsolete nodes.

***

## &#x274C; Obsolete Nodes
`BAD: Uses older version of the desktop wallet on an outdated blockchain.`

![Screenshot of Pulsar Coin debug.log file disconnecting obsolete versions](https://i.imgur.com/OFPepYy.png)

> [!CAUTION]
> * An obsolete node does not participate in the current version of the PLSR blockchain.
> * An obsolete node will not throw an error to the user.
> * An obsolete node shows the appearance of normal operation.
> * Proof-of-Stake rewards earned while obsolete will not carry over to the new blockchain.
> * Obsolete nodes cannot connect to valid nodes and vice-versa.

Obsolete nodes will continue to chatter among themselves in a separate, invalid, and old blockchain after a fork. Obsolete nodes arise when users fail to upgrade their wallet software to the latest valid version in a timely fashion. 

While seed nodes, master nodes, exchanges, and a majority of users operate on the newest version of the wallet and blockchain, obsolete nodes form their own secluded community and operate apart from valid nodes on the current blockchain. 

These obsolete nodes continue to generate proof-of-stake rewards and give the APPEARANCE of normal operation.

`Avoid Operating an Obsolete Node:`
* Download the latest desktop PLSR wallet: [Pulsar Coin ("PLSR") Desktop Wallet](https://github.com/Pulsar-Coin/Pulsar-Coin-Cryptocurrency/releases); 
* Use the discord PLSR wallet:  [Pulsar Coin ("PLSR") Discord Wallet](https://discord.com/invite/VuDakSctNX); and
* Follow [Team Pulsar Coin](https://linktr.ee/teampulsarcoin) on social media.
* Verify your wallet version: Click `Help` &#x2192; `About Pulsar`; or Click `Help` &#x2192; `Debug window` &#x2192; `Information`.

<details>
<summary>
&#x1F50E; CLICK HERE TO SEE SCREENSHOTS OF WHERE TO VERIFY YOUR WALLET VERSION
</summary>

![Click Help - About Pulsar](https://i.imgur.com/LhSVdNcl.png)
<br>![Click Help - Debug Window - Information](https://i.imgur.com/4jgASMil.png)
</details>

`Obsolete Node Communication Behavior:`

> [!CAUTION]
> * OBSOLETE NODES ~~must~~ can allow connections originating from all other node types. 
> * If OBSOLETE NODE allows 5995 (TCP), then OBSOLETE NODE state = &#x2705; OPEN.
> * If OBSOLETE NODE disallows 5995 (TCP), then OBSOLETE NODE state = &#x274C; CLOSED.
> * OBSOLETE NODES will &#x2192; &#x2705; connect to other OBSOLETE node types that allow/open/forward port 5995 (TCP) in the destination ENV.
> * OBSOLETE NODES DO NOT KNOW THAT THEY ARE ON THE INCORRECT BLOCKCHAIN.
> * OBSOLETE NODES will still appear to earn proof-of-stake rewards -- however these rewards will not carry over to the new blockchain upon upgrading.

***

# &#x1f528; Node Repair & Update
`Updating binaries is necessary but alone might be insufficient.`

> [!IMPORTANT]
> * Required: Update all PLSR files to the [latest version](https://github.com/Pulsar-Coin/Pulsar-Coin-Cryptocurrency/releases).
> * &#x2705; If updating binaries occurs BEFORE the fork date, the `blocks` and `chainstate` folders can be left alone.
> * &#x274C; If updating binaries occurs AFTER the fork date, the `blocks` and `chainstate` folder will have to be replaced with the [latest snapshot](https://github.com/Pulsar-Coin/Pulsar-Coin-Cryptocurrency/releases).

<u>**Windows PLSR File(s): Default Locations:**</u>

> [!NOTE]
> * Ensure that the Pulsar wallet is allowed communication in the Windows firewall.

* The `wallet.dat` file is located in: `%appdata%\Pulsar\wallets`.
* The `blocks` and `chainstate` folders are located in: `%appdata%\Pulsar%`.
* `pulsar-qt.exe` is located in: `C:\Program Files\Pulsar`.
* `pulsar-cli.exe` and `pulsard.exe` are located in: `C:\Program Files\Pulsar\daemon`.

<u>**Linux GUI PLSR File(s): Default Locations:**</u>

![Linux Lite OS hosting the Pulsar Coin wallet environment](https://i.imgur.com/Xk2XHyj.png)

> [!NOTE]
> * For Linux Lite GUI installations, to reveal the `.pulsar` directory located in `/home/<user>/`, you will need to use the file manager to open the `/home/<user>/` folder then click `View` and then tick the `Show Hidden Files` box.

![Show hidden files to reveal .pulsar directory in Linux Lite](https://i.imgur.com/sPgRfGl.png)

* The `wallet.dat` file is located in: `/home/<user>/.pulsar/wallets`. 
* The `blocks` and `chainstate` folders are located in: `/home/<user>/.pulsar/`.
* `pulsar-qt` is located at a chosen location (I created a 'Pulsar' folder on the Desktop and place it there).
* `pulsar-cli` and `pulsard` are located in a chosen location: (I created a 'Pulsar' folder on the Desktop and place them there).

***

## &#x1f528; Update Procedure

`Update Procedure`
1. Back up the `wallet.dat` file to a secure location, such as a removable thumb drive, while the old wallet program is running;

> [!TIP]
> * Instead of using the generic `wallet.dat` filename for backups, use a descriptive filename such as `plsr-wallet-<ADDRESS>.dat`. This will assist in backup management. When restoring a wallet, copy the `plsr-wallet-<ADDRESS>.dat` file from the removable thumb drive back to the `wallets` directory and rename `plsr-wallet-<ADDRESS>.dat` back to `wallet.dat`. 

2. Shut down the old wallet program.
3. Edit `pulsar.conf`. Remove all entries of `addnode=` and `banscore=` and `maxconnections=` if present.

* An optimal `pulsar.conf` file uses as few entires as necessary and instead relies on hardcoded values in the source code.

```
# pulsar.conf

rpcuser=username
rpcpassword=password
server=1
listen=1
daemon=1
port=5995
rpcport=5996
rpcbind=127.0.0.1
rpcallowip=127.0.0.1
```

4. Update the PLSR binary files to the [latest version](https://github.com/Pulsar-Coin/Pulsar-Coin-Cryptocurrency/releases).
5. To fix an OBSOLETE node, delete the `blocks` and `chainstate` folders while the wallet is shutdown/closed.

> [!TIP]
> * It is recommended to download and install a .zip [recent snapshot](https://github.com/Pulsar-Coin/Pulsar-Coin-Cryptocurrency/releases) archive of the `blocks` and `chainstate` folders to repair an invalid node or to provision a new node; use the single latest file - older snapshots are kept for historical and transparency reasons.
> * Older snapshot files appear at the top of the list while newer snapshot files appear at the bottom of the list.
> <br><br>![Pulsar Blocks and Chainstate ZIP Update ](https://i.imgur.com/zAEkTgsl.png)

> [!NOTE]
> * Wallets will auto-syncronize new information created between the snapshot time/date and the installation time/date.
> * The naming structure of [PLSR blockchain snapshots](https://github.com/Pulsar-Coin/Pulsar-Coin-Cryptocurrency/releases) is: `blocks_chainstate_YYYY-MM-DD.zip`, where **YYYY**=Year, **MM**=Month, and **DD**=Day. Use the latest snapshot for faster syncronization to the blockchain.
> * You must extract the folder contents of the .zip file to expose the neccessary folders and files contained therein; placing the untouched .zip archive in the `datadir` folder is useless.

> [!CAUTION]
> * Ensure that multiple installations, and thus multiple wallet versions, do not appear at different locations in your environment.

6. Restart the wallet.

> [!NOTE]
> * When the wallet restarts, it will load blocks from the snapshot file if the snapshot file was used.
> <br><br>![Pulsar Wallet loading blocks at startup](https://i.imgur.com/dYTmNkhl.png)

> [!NOTE]
> * If a snapshot file was used, the wallet will download any new blocks created after the snapshot.
> <br><br>![Pulsar wallet downloading new blocks created after the snapshot](https://i.imgur.com/epdhgPUl.png)

***