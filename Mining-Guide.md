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
:: MiningPools.Pro CURVEHASH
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

[Miningpools.pro](https://miningpools.pro/) supports Pulsar payouts using different mining algorithms beyond just Curvehash and MinotaurX alone. Even though both [Pulsar-Curvehash](https://miningpools.pro/site/gomining?algo=curvehash&symbol=PLSR&coinid=1426) and [Pulsar-MinotaurX](https://miningpools.pro/site/gomining?algo=minotaurx&symbol=PLSRCPU&coinid=1438) are still available, this pool offers additional algorithms, such as Ghostrider, to acquire Pulsar. The Pulsar Auto-Exchange was designed to support Pulsar's price on exchanges through buy-orders while rewarding miners for their hashrate contribution as payouts in PLSR.
```
:: SRBMiner Miningpools.pro
SRBMiner-MULTI.exe --algorithm ghostrider --pool stratum+tcp://miningpools.pro:5477 --wallet <PLSR_wallet>.<Worker_Name> --password c=PLSR
```


