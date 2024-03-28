# PulsarCoin Mining Guide

### UPDATE: Due to the development of **GPU** miners for the curvehash algorithm, it is currently inefficient to mine Pulsar with a **CPU**. Join the [PulsarCoin Discord](https://discord.com/invite/VuDakSctNX) for the latest mining developments and discussion. 

## Requirements
To get started mining PulsarCoin you will need:
 - a PC with a 64-bit x86 CPU
 - the latest [SRBMiner](https://github.com/doktor83/SRBMiner-Multi/releases) for Windows or Linux
 - A [Pulsar wallet](Getting-Started-Guide#1-get-the-pulsar-wallet) address to receive mining rewards

## Profitability

Whether it is profitable for you to mine PLSR depends on your hardware and electricity cost. If the cost of electricity is higher than the cost to buy the same amount of PLSR/day, then you may want to [buy PLSR](Getting-Started-Guide#2-buy-or-mine-your-first-plsr) and [stake it](Getting-Started-Guide#3-stake-your-plsr-to-earn-more).

As difficulty changes, individual earnings may fluctuate.

## Start Mining

### Choose a Mining Pool

Check the list of pools and their supported algos on [GPU | Curvehash | MiningPoolStats.stream](https://miningpoolstats.stream/pulsarcoin-curvehash) and/or [CPU | MinotaurX | MiningPoolStats.stream](https://miningpoolstats.stream/pulsarcoin-minotaurx) and pick a pool. Some pools offer different features or have dedicated communities to offer help/advice.

### Install the Mining App

1. Download the latest [SRBMiner](https://github.com/doktor83/SRBMiner-Multi/releases) for your OS (Windows or Linux).

2. Extract the archive. You should have a folder called `SRBMiner-Multi-2-4-7` (the naming structure will reflect the mining program version) with `SRBMiner-MULTI` and a bunch of batch files (.bat) or shell scripts (.sh) called `start-mining-<coin>`. Edit the `start-mining-pulsar` file and replace the `SRBMiner-MULTI` line with the correct one for the pool you chose. See below for more details on how to [configure your miner](#configure-your-miner).

### Configure Your Miner

Many pools have a configuration generator that produces a string of text you can copy/paste into different miners. Below are two examples for Windows using MiningPools.pro. Replace `<PLSR_wallet>` with your Pulsar wallet receiving address, and `<Worker_Name>` with a name you would like to use to identify your miner on the pool.
```
:: MiningPools.pro CURVEHASH
SRBMiner-MULTI.exe --algorithm curvehash --pool stratum+tcp://miningpools.pro:5241 --wallet <PLSR_wallet>.<Worker_Name> --pasword c=PLSR
```
```
:: MiningPools.pro MINOTAURX
SRBMiner-MULTI.exe --algorithm minotaurx --pool stratum+tcp://miningpools.pro:4076 --wallet <PLSR_wallet>.<Worker_Name> --password c=PLSR
```
View your mining status:
```
https://miningpools.pro/?address=<PLSR_wallet>
```
***

## Pulsar Auto-Exchange

* Note: Users often acquire _**higher**_ Pulsar pool payouts using different algorithms on Auto-Exchange pools when compared to using either Curvehash or MinotaurX. In other words, with all things being equal, directing hashrate at an auto-exchange pool tends to payout more than directing the same hashrate to either Curivehash or MinotaurX. YMMV.

[Miningpools.pro](https://miningpools.pro/) supports Pulsar payouts using different mining algorithms beyond just Curvehash and MinotaurX alone. Even though both [Pulsar-Curvehash](https://miningpools.pro/site/gomining?algo=curvehash&symbol=PLSR&coinid=1426) and [Pulsar-MinotaurX](https://miningpools.pro/site/gomining?algo=minotaurx&symbol=PLSRCPU&coinid=1438) are still available, this pool offers additional algorithms, such as Ghostrider, to acquire Pulsar. The Pulsar Auto-Exchange was designed to support Pulsar's price on exchanges through creating buy-orders while rewarding miners for their hashrate contribution as payouts in Pulsar Coin ("PLSR").
```
:: SRBMiner Auto-Exchange Miningpools.pro
SRBMiner-MULTI.exe --algorithm ghostrider --pool stratum+tcp://miningpools.pro:5477 --wallet <PLSR_wallet>.<Worker_Name> --password c=PLSR
```

### XMRig-CC: Alternative Mining Software

Another piece of mining software worth mentioning is [XMRig-CC](https://github.com/Bendr0id/xmrigCC/releases). While using XMRig-CC on one machine is just fine, the advantage of XMRig-CC comes into focus when there are several mining computers using the same Local Area Network (LAN). After configuring XMRig-CC, one computer on the network would run the server program and the other machines on the network would be configured to interface with the server. Through a web interface from the server, a user could monitor the performance of all connected machines, push out new configuration files to each machine on the network, as well as push out new versions of the mining program. Please consult [XMRig-CC's README](https://github.com/Bendr0id/xmrigCC/blob/master/README.md) for complete setup instructions.

### XMRig-CC: Sample configuration file

Upon first installation of XMRig-CC, a default configuration file named `config.json` will be created in the `miner` directory. 

However, in the below example, I showcase the content of **my** customized XMRig-CC `config.json` file which was designed to take advantage of two Pulsar auto-exchange pools. This sample configuration file will need you to replace `<PLSR_wallet>` with your Pulsar wallet receiving address, and `<Worker_Name>` with a name you would like to use to identify your miner on the pool. Other changes the pool's stratum might be needed, depending on your geo-location (na/eu).

```
{
    "api": {
        "id": null,
        "worker-id": null
    },
    "http": {
        "enabled": false,
        "host": "127.0.0.1",
        "port": 3344,
        "access-token": null,
        "restricted": true
    },
    "autosave": true,
    "background": false,
    "colors": true,
    "title": true,
    "randomx": {
        "init": -1,
        "init-avx2": -1,
        "mode": "auto",
        "1gb-pages": true,
        "rdmsr": false,
        "wrmsr": false,
        "cache_qos": false,
        "numa": true,
        "scratchpad_prefetch_mode": 1
    },
    "cpu": {
        "enabled": true,
        "huge-pages": true,
        "huge-pages-jit": false,
        "hw-aes": true,
        "priority": null,
        "max-cpu-usage": null,
        "memory-pool": false,
        "yield": true,
        "force-autoconfig": true,
        "max-threads-hint": 100,
        "asm": true,
        "argon2-impl": null,
        "argon2": [],
        "cn": [],
        "cn-lite": [],
        "ghostrider": [],
        "cn/upx2": false,
        "cn-pico": false,
        "cn-lite/0": false,
        "cn/0": false,
        "cn/gpu": false,
        "cn-heavy/0": false,
        "rx/arq": false,
        "rx/keva": false,
        "rx/wow": false,
        "rx/0": false,
        "rx/yada": false
    },
    "opencl": {
        "enabled": false,
        "cache": false,
        "loader": null,
        "platform": "AMD",
        "adl": true,
        "cn-lite/0": false,
        "cn/0": false
    },
    "cuda": {
        "enabled": false,
        "loader": null,
        "nvml": true,
        "cn-lite/0": false,
        "cn/0": false
    },
    "log-file": null,
    "donate-level": 1,
    "donate-over-proxy": 0,
    "pools": [
        {
            "algo": "ghostrider",
            "coin": null,
            "url": "stratum+tcp://na.raptorhash.net:6900",
            "user": "<PLSR_wallet>.<Worker_Name>",
            "pass": "",
            "rig-id": null,
            "nicehash": false,
            "keepalive": false,
            "enabled": true,
            "tls": false,
            "tls-fingerprint": null,
            "daemon": false,
            "socks5": null,
            "self-select": null,
            "submit-to-origin": false
        },
        {
            "algo": "ghostrider",
            "coin": null,
            "url": "stratum+tcp://miningpools.pro:5477",
            "user": "<PLSR_wallet>.<Worker_Name>",
            "pass": "c=PLSR",
            "rig-id": null,
            "nicehash": false,
            "keepalive": false,
            "enabled": true,
            "tls": false,
            "tls-fingerprint": null,
            "daemon": false,
            "socks5": null,
            "self-select": null,
            "submit-to-origin": false
        }		
    ],
    "retries": 5,
    "retry-pause": 5,
    "print-time": 60,
    "health-print-time": 60,
    "dmi": true,
    "syslog": false,
    "tls": {
        "enabled": false,
        "protocols": null,
        "cert": null,
        "cert_key": null,
        "ciphers": null,
        "ciphersuites": null,
        "dhparam": null
    },
    "cc-client": {
        "enabled": false,
        "use-remote-logging": false,
        "upload-config-on-start": false,
        "servers": [
            {
                "url": "127.0.0.1:3344",
                "access-token": "mySecret",
                "use-tls": false
            }
        ],
        "worker-id": null,
        "reboot-cmd": null,
        "update-interval-s": 10,
        "retries-to-failover": 5
    },
    "dns": {
        "ipv6": false,
        "ttl": 30
    },
    "user-agent": null,
    "verbose": 0,
    "watch": true,
    "pause-on-battery": false,
    "pause-on-active": false
}
```
View your mining status:
```
https://raptorhash.net/?address=<PLSR_wallet>
https://miningpools.pro/?address=<PLSR_wallet>
```