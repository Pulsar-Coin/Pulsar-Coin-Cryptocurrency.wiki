# Mining PLSR

## &#x1F4AA; Emission Mining
`Secures the PLSR Blockchain`

> [!WARNING]
> * Mining on the same computer system that also hosts the Pulsar wallet decreases the wallet's PoS performance.

In emission Proof-of-Work ("PoW") mining, both CPU mining using the MinotaurX algorithm and GPU mining using the Curvehash algorithm secure  transactions on the PLSR blockchain by participating in the consensus mechanism of the network. Miners, whether using CPUs or GPUs, validate and confirm transactions by solving complex mathematical puzzles, ensuring their legitimacy. These puzzles require significant computational power to solve, which acts as a barrier against fraudulent transactions. Once a miner successfully solves a puzzle, they create a new block containing verified transactions and add it to the blockchain. The decentralized nature of mining, whether CPU or GPU-based, ensures that no single entity can control the transaction verification process, thereby enhancing the security and integrity of the blockchain network.

### Emission PLSR Pools

> [!NOTE]
> * Each pool publishes their own connection requirements, such as port number and password.

A mining pool is a collaborative effort among multiple cryptocurrency miners to combine their computing power and increase their chances of successfully mining blocks. By pooling resources in shared mining, miners can collectively solve complex mathematical problems faster, leading to more consistent rewards. When a mining pool successfully mines a block, the rewards are distributed among participants in shared mining based on their contributed computational power. This method helps reduce the variance in rewards compared to solo mining and provides smaller miners with a more predictable income stream. Ultimately, mining pools make the mining process more efficient and accessible to a wider range of participants.

`Curvehash Pools:` [PLSR Curvehash Pools](https://miningpoolstats.stream/pulsarcoin-curvehash)
<br>`MinotaurX Pools:` [PLSR MinotaurX Pools](https://miningpoolstats.stream/pulsarcoin-minotaurx)
<br>`Pulsar Explorer:` [Pools listed on Pulsar Explorer](https://explorer.pulsarcoin.info/mining/)

### Emission PLSR Software
#### SRBMiner-Multi
&#x1F53D; `Download:` [SRBMiner-Multi](https://github.com/doktor83/SRBMiner-Multi/releases)

The [SRBMiner-Multi Readme](https://github.com/doktor83/SRBMiner-Multi/blob/master/Readme) indicates support for Pulsar Coin's Curvehash algorithm on CPUs and on AMD GPU's and Pulsar Coin's MintotaurX algorithm on CPUs.

```
:: MiningPools.pro CURVEHASH - EMISSION MINING
SRBMiner-MULTI.exe --algorithm curvehash --pool stratum+tcp://miningpools.pro:5241 --wallet <PLSR_wallet>.<Worker_Name> --password c=PLSR
```
```
:: MiningPools.pro MINOTAURX - EMISSION MINING
SRBMiner-MULTI.exe --algorithm minotaurx --pool stratum+tcp://miningpools.pro:4076 --wallet <PLSR_wallet>.<Worker_Name> --password c=PLSR
```

#### WildRig Multi
&#x1F53D; `Download:` [WildRig Multi](https://github.com/andru-kun/wildrig-multi/releases)

The [WildRig Multi Readme](https://github.com/andru-kun/wildrig-multi/blob/master/README.md) indicates support for Pulsar Coin's Curvehash algorithm on GPUs.

```
:: MiningPools.pro CURVEHASH - EMISSION MINING
wildrig.exe --algo curvehash --url stratum+tcp://miningpools.pro:5241 --user <PLSR_wallet>.<Worker_Name> --pass c=PLSR
```
***

### HiveOS PLSR Emission Mining

> [!IMPORTANT]
> * Login to your HiveOS account and click `Wallets` &#8594; `Add Wallet`.
> * The "New Wallet" screen will appear and the background will dim.
> * Select PLSR for the coin.
> * Input your Discord Wallet address or your Desktop Wallet address.
> * Give this address a unique name, especially if you plan on using several different PLSR addresses.
> * Click `Create`.

<details>
<summary>
&#x1F50E; CLICK HERE TO SEE SCREENSHOT OF CREATING YOUR PLSR ADDRESS ON HIVEOS
</summary>

![The PLSR address you input on HiveOS serves as the deposit address.](https://i.imgur.com/PeExZLil.png)
</details>

> [!IMPORTANT]
> * Now click on `Flight Sheets`
> * For the Coin, select PLSR.
> * In the wallet square, use the dropdown arrow to select the unique name associated with your PLSR address.
> * In the pool square, use the dropdown arrow to select `Configure in miner`.
> * In the miner square, use the dropdown arrow select `SRBMiner-Multi`.
> * After selecting SRBMiner-Multi, click on the yellow `Setup Miner Config`.

<details>
<summary>
&#x1F50E; CLICK HERE TO SEE SCREENSHOT OF CREATING A PLSR FLIGHTSHEET ON HIVEOS
</summary>

![The Next step to Emission mine on HiveOS is to create flight sheet.](https://i.imgur.com/daV3R6xl.png)
</details>

> [!IMPORTANT]
> * The SRBMiner-Multi configuration window will appear and the background will dim.
> * For the Hash algorithm, either select `curvehash` or `minotaurx`.
> * For wallet, input: `%WAL%`.
> * For Worker name, input: `%WORKER_NAME%`.
> * For Pool server:port, input: `stratum+tcp://miningpools.pro:5241` for **curvehash**. If **minotaurx**, then input: `stratum+tcp://miningpools.pro:4076`.
> * For Pass, input: `c=PLSR`.
> * For Plugin and device configs, input: `--disable-cpu` for **curvehash** or `--disable-gpu` for **minotaurx**.

<details>
<summary>
&#x1F50E; CLICK HERE TO SEE SCREENSHOT OF CONFIGURING SRBMINER-MULTI FOR CURVEHASH/MINOTAURX ON HIVEOS
</summary>

![The Next step to Emission mine on HiveOS using Curvehash is to configure SRBMiner-Multi.](https://i.imgur.com/9X5czaVl.png)
<br>![The Next step to Emission mine on HiveOS using MinotaurX is to configure SRBMiner-Multi.](https://i.imgur.com/AlMNR5ul.png)
</details>

***

## &#x1F4B5; Investment Mining
&#x1F4C8; `Enhances PLSR's trading volume and price on exchanges`
<br>&#x1F4B0; `Miners stand to earn more PLSR when compared to Emission Mining`

> [!WARNING]
> * Mining on the same computer system that also hosts the Pulsar wallet decreases the wallet's PoS performance.

Investment mining involves miners directing their hashing power towards an auto-exchange pool, where they become PLSR exchange buyers. **By doing so, miners can potentially earn rewards beyond those allocated in emission mining.** Within the auto-exchange pool, miners mine alternative cryptocurrencies, such as coins involving the Ghostrider algorithm, which are automatically sold for USDT on an exchange. The acquired USDT is then used to execute buy orders for PLSR, stimulating PLSR's price dynamics, generating public interest in PLSR, and increasing trade volume for PLSR. Miners receive their PoW mining rewards in PLSR, as the pool actively fulfills exchange-listed buy orders for PLSR. More miners contributing to the investment mining pools lead to better returns and higher Pulsar Coin prices, benefiting the entire community of PLSR investors.

### Investment PLSR Pools

> [!NOTE]
> * Not all auto-exchange pools support PLSR's trade activity on listed exchanges. For example, some popular auto-exchange pools exchange coins **INTERNALLY**, meaning that the pool waits to collect enough coin from miners **BEFORE** conducting an internal swap **BETWEEN MINERS** within the pool itself. No transactions are performed outside of these pools. Investment pools, on the other hand, sell mined coins on a supported exchange for USDT and then use the resulting USDT to purchase PLSR also listed on the public exchange.

`Investment Pool:` &#x1F947; [MiningPools.pro](https://miningpools.pro/)
<br>`Investment Pool:` &#x1F948; [RaptorHash.net](https://raptorhash.net/)

### Investment PLSR Software
#### SRBMiner-Multi

&#x1F53D; `Download:` [SRBMiner-Multi](https://github.com/doktor83/SRBMiner-Multi/releases)

The [SRBMiner-Multi Readme](https://github.com/doktor83/SRBMiner-Multi/blob/master/Readme) indicates support for the Ghostrider algorithm on CPUs.

```
:: MiningPools.pro GHOSTRIDER - INVESTMENT MINING
SRBMiner-MULTI.exe --algorithm ghostrider --pool stratum+tcp://miningpools.pro:5477 --wallet <PLSR_wallet>.<Worker_Name> --password c=PLSR
```

#### XMRigCC
&#x1F53D; `Download:` [XMRigCC](https://github.com/Bendr0id/xmrigCC/releases)

The [XMRigCC Readme](https://github.com/Bendr0id/xmrigCC/blob/master/README.md) indicates support for the Ghostrider algorithm on CPUs.

Using XMRigCC is different from using SRBMiner-Multi. The configuration parameters for XMRigCC are contained in the `config.json` file.

<details>
<summary>
&#x1F50E; CLICK HERE TO SEE AN EXAMPLE config.json FILE;
<br>&emsp;&#x1F397; Remember to edit the default value in the user field.
</summary>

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
        "rdmsr": true,
        "wrmsr": true,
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
</details>

***

### HiveOS PLSR Investment Mining

> [!IMPORTANT]
> * The same process for creating a wallet for Emission Mining is the same for Investment Mining.
> * In the flight sheet in the miner square, click the down arrow to select `XNRig (new)`.
> * Click on `Setup Miner Config`.
> * For Hash algorithm, choose: `Ghostrider (RTM)`.
> * For Wallet template, input: `%WAL%.%WORKER_NAME%`.
> * For Pool URL, input: `stratum+tcp://na.raptorhash.net:6900`. On the line under it, also input: `stratum+tcp://miningpools.pro:5477`.
> * For Pass, input: `c=PLSR`.
> * For CPU hugepages, input: `1248`.
> * Ensure that the `CPU on` button is enabled.
> * In the Miner Fork square, choose: `xmrigcc`.
> * For CPU configuration, enter the following:

```
"cpu": {
  "huge-pages": true,
  "hw-aes": null,
  "priority": null,
  "memory-pool": false,
  "asm": true
}
```

<details>
<summary>
&#x1F50E; CLICK HERE TO SEE SCREENSHOT OF CONFIGURING XMRIGCC FOR GHOSTRIDER ON HIVEOS
</summary>

![Configure XMRigCC to use the Ghostrider algorithm to obtain PLSR on HiveOS 01](https://i.imgur.com/fgSPZY9l.png)
<br>![Configure XMRigCC to use the Ghostrider algorithm to obtain PLSR on HiveOS 02](https://i.imgur.com/cDmkbxCl.png)
</details>


***

# Proof-of-Stake ("PoS")
`Larger staking balances increase PoS reward frequency in both the PLSR Desktop Wallet and in the PLSR Discord Wallet.`

Proof-of-Stake ("PoS") is a consensus mechanism used to authenticate transactions. In PoS, validators are chosen to create new blocks and verify transactions based on the amount of cryptocurrency they hold and are willing to "stake" or lock up as collateral. Validators are selected to create blocks in a deterministic manner, usually based on factors like the amount of cryptocurrency they hold and how long it has been staked. Unlike Proof-of-Work (PoW), which relies on computational power, PoS is more energy-efficient as it doesn't require massive amounts of computing power to secure the network.

## &#x1F4AB; PLSR Desktop Wallet PoS
### Wallet Encryption
`Wallet Encryption + Balance are necessary conditions for PoS eligibility in the PLSR Desktop Wallet.`

* **As of April 2024, a **daily average** of 45 PLSR is earned per 87,000 - 100,000 PLSR staked in the wallet.**

> [!IMPORTANT]
> * Click: `Settings` &#8594; &#x1F512; `Encrypt Wallet`
> * Enter the new passphrase to the wallet. Please use a passphrase of **ten or more random characters** or **eight or more words**.
> * Click `Ok`.
> <br><br>![Pulsar Wallet Encryption](https://i.imgur.com/Tfsnz0bl.png)

> [!IMPORTANT]
> **Confirm wallet encryption**
> * Warning: If you encrypt your wallet and lose your passphrase, you will **LOSE ALL OF YOUR PULSARS**!
> * Are you sure you wish to encrypt your wallet?
> * Click `Yes`.
> <br><br>![Pulsar confirm wallet encryption](https://i.imgur.com/vIpAjSrl.png)

> [!IMPORTANT]
> **Wallet encrypted**
> * Pulsar will close now to finish the encryption process. Remember that encrypting your wallet cannot fully protect your pulsars from being stolen by malware infecting your computer.
> * **IMPORTANT: Any previous backups you have made of your wallet file should be replaced with the newly generated, encrypted wallet file. For security reasons, previous backups of the unencrypted wallet file will become useless as soon as you start using the new, encrypted wallet.**
> * Click `Ok`.
> <br><br>![Pulsar Wallet Encrypted](https://i.imgur.com/c0alFPcl.png)

### &#x1F513; Unlocking the wallet
> [!IMPORTANT]
> **Unlocking wallet for PoS**
> * Reload the wallet after completing the encryption process.
> * Info: Staking suspended due to locked wallet.
> * To unlock: Click `Help` &#8594; `Debug window` &#8594; `Console`
> * Type: `walletpassphrase "<pw>" 94608000 true` &#8594; Hit `Enter` on keyboard.<br>_Substitute `<pw>` for your own passphrase._
> <br><br>![Unlocking Encrypted Pulsar Wallet for Proof-of-Stake rewards](https://i.imgur.com/fDRD5xYl.png)

### &#x1F534; Backup the wallet
> [!IMPORTANT]
> **Backup your Encrypted Wallet!**
> * Click `File` &#8594; `Backup Wallet`
> * Select the location of the backup; backup to a removable thumb drive.
> * Give your backup a descriptive name such as: `plsr-wallet-<ADDRESS>.dat`. This helps with wallet management.
> * Click `Save` to write the backup file.
> <br><br>![After encrypting your PLSR wallet, create a backup of it with a descriptive naming scheme and place on a removable thumb drive.](https://i.imgur.com/CCXp5Wyl.png)

## &#x1F525; PLSR Discord Wallet PoS

Because the PLSR Discord Wallet uses Discord as its "frontend," the process of staking in the PLSR Discord Wallet will be different than staking in the PLSR Desktop wallet. It is important to keep in mind that the PLSR Discord wallet allows staking a balance >= 100 PLSR, meaning that a user must accumulate a working balance of >= 100 PLSR in their Discord wallet address from emission mining, investment mining, exchange purchases, or from user-to-user transactions before the Discord Wallet allows staking to take place. 

> [!IMPORTANT]
> * Earning staking rewards in the Discord PLSR Wallet first requires a PLSR address created through the Pulsar Discord interface.
> * Sending commands to the PLSR Discord wallet must occur in the [#wallets](https://discord.com/channels/937486623770296321/1067310849565413396) channel after executing the `/plsr-gui` command.
> * Users of the PLSR Discord Wallet must use 2FA and must verify their identity by phone before sending commands in the channel.
> <br><br>![Phone verification must occur before accessing the Discord PLSR wallet.](https://i.imgur.com/CCeKYHsl.png)

> [!IMPORTANT]
> * Clicking on the `Balance` button reveals: (a.) the working balance, (b.) the stake balance, and (c.) the exchange balance.
> * The Pulsar Bot will post this information in the channel as a message that only the user can see.
> <br><br>![Clicking the "Balance" button reveals the existing working balance and the existing stake balance.](https://i.imgur.com/Ld5he2Kl.png)

> [!IMPORTANT]
> * Clicking on the `Stake` button will darken the screen background as a Stake prompt window appears in the foreground.
> * Users may choose to stake any working balance >= 100 PLSR.
> * Click the `Submit` button to continue.
> <br><br>![Clicking on the Stake button will darken the screen and prompt the user for an amount to stake from the working balance.](https://i.imgur.com/rb93CSQl.png)

> [!IMPORTANT]
> * The Pulsar Bot will post the amount added to the stake balance as a confirmation message that only the user can see.
> <br><br>![The user will receive confirmation of the amount that was staked.](https://i.imgur.com/u6aVOwDl.png)

> [!IMPORTANT]
> * Clicking on the `Balance` button again will show the updated working balance and the updated staking balance.
> <br><br>![Clicking on the Balance button oncemore will reveal the new working balance and the new stake balance.](https://i.imgur.com/j0NpBtPl.png)

***

# Proof-of-Service ("PoSe")
`Requires 1M PLSR Investment and Special Provisioning`

Proof-of-Service ("PoSe") is a consensus mechanism used to authenticate transactions. In PoSe, masternodes receive a fixed percentage of daily blockchain emissions in exchange for their effort to secure the Pulsar blockchain. While the PoS rewards mechanism and the PoSe rewards mechanism share some similarities, they are not identical. Both PoS and PoSe leverage PLSR balances to secure the Pulsar Blockchain and both serve as methods of savings within the ecosystem. However, it is important to note that a user cannot simultaneously earn PoS rewards and PoSe rewards using the same balance within the same wallet. 

***

# &#x1F4C8; Trading PLSR

> [!WARNING]
> * This guide is for informational purposes only;
> * Users assume full liability for understanding and implementing the concepts described;

Trading PLSR occurs on exchanges that list "PLSR" as an asset, such as [XeggeX](https://xeggex.com/asset/PLSR). As PLSR grows in popularity, it will be listed on more exchange platforms along with additional trading pairs. The primary and most common trading pair across exchange platforms is [PLSR/USDT](https://xeggex.com/market/PLSR_USDT).

The following example guide is for those who are interested in accumulating PLSR Coin using fiat currency and USDT-TRC20. This example guide assumes that you have successfully created a unique PLSR Address using either the PLSR Discord Wallet or the PLSR Desktop Wallet.

## Step 1: Fiat

* Sign up for an account with an onboarding exchange that supports fiat bank transfers, such as [Coinbase](https://www.coinbase.com/) or [Kraken](https://www.kraken.com/).
* Connect your bank account to your onboarding exchange account by following the instructions provided by the onboarding exchange.
* Verify that the onboarding exchange supports both **deposits** and **withdrawals** in USDT on various networks, such as USDT-ERC20 (Ethereum), USDT-TRC20 (Tron), and USDT-BEP20 (Binance) to name a few. This ensures maximum compatibility when sending USDT from the onboarding exchange to exchanges offering the PLSR/USDT trading pair.
* Use a bank transfer to buy the amount of USDT you want. If possible, opt for purchasing USDT-TRC20 to benefit from lower transaction fees offered on the Tron Network. 
* Some onboarding exchanges, including [Kraken](https://www.kraken.com/), allow purchasing USDT and withdrawing/sending it to a network address of your choice, such as USDT-TRC20.
* Once you have purchased USDT via bank transfer on your chosen onboarding exchange, you can transfer it to another exchange where PLSR/USDT trading pairs are available.

> * Note: you must have already created a "deposit" addresses in the next step so that you know the destination address of this USDT-TRC20 withdrawal.

<details>
<summary>
&#x1F50E; CLICK HERE TO SEE HOW TO WITHDRAWAL USDT-TRC20 FROM KRAKEN ON THE TRON NETWORK.
</summary>

<br>&emsp; ![Withdrawal USDT from Kraken using the Tron Network 01](https://i.imgur.com/5zS8NTLl.png)
<br>&emsp; ![Withdrawal USDT from Kraken using the Tron Network 02](https://i.imgur.com/aayswecl.png)
<br>&emsp; ![Withdrawal USDT from Kraken using the Tron Network 03](https://i.imgur.com/hQRhLzEl.png)
</details>

## Step 2: USDT

* Register for an account on an exchange that offers the PLSR/USDT trading pair, such as [XeggeX](https://xeggex.com/).
* Obtain your USDT <u>deposit</u> address on Xeggex using the USDT-TRC20 protocol if the onboarding exchange allows sending/withdrawing using the Tron Network.
* Keep in mind that there are various networks that support USDT, such as USDT-TRC20 (Tron), USDT-ERC20 (Ethereum), USDT-BEP20 (Binance), etc. It's crucial that when you transfer USDT from the onboarding exchange to XeggeX, both the sending address and the receiving deposit addresses use the same network to prevent loss of funds.
* Now that you are able to withdrawal USDT-TRC20 from the onboarding exchange to your USDT-TRC20 address on the exchange listing the USDT/PLSR trading pair, execute the send/withdrawal transaction on the onboarding exchange and wait until the destination exchange confirms that the transaction has completed.

<details>
<summary>
&#x1F50E; CLICK HERE TO SEE HOW TO CREATE A RECEIVING/DEPOSIT USDT-TRC20 ADDRESS ON XEGGEX.
</summary>

<br>&emsp; ![Creating a USDT-TRC20 DEPOSIT address on XeggeX 01](https://i.imgur.com/wF2zHqgl.png)
<br>&emsp; ![Creating a USDT-TRC20 DEPOSIT address on XeggeX 02](https://i.imgur.com/0OYAf40l.png)
<br>&emsp; ![Creating a USDT-TRC20 DEPOSIT address on XeggeX 03](https://i.imgur.com/gtfEidVl.png)
</details>

## Step 3: PLSR

* On [XeggeX](https://xeggex.com/asset/PLSR), purchase PLSR using USDT either through a "Limit Order," "Market Order," or "Trigger Order."
* A cryptocurrency <u>**limit order**</u> is a type of trade order placed by an investor to buy or sell a digital asset at a specified price or better. It only executes if the market reaches the designated price, ensuring the trade occurs at the desired price point.
* A cryptocurrency <u>**market order**</u> is a trade order placed by an investor to buy or sell a digital asset at the current market price. It executes immediately at the best available price, regardless of any price fluctuations.
* A cryptocurrency <u>**trigger order**</u> is a conditional trade order placed by an investor to buy or sell a digital asset once a specific price point is reached. Once the trigger condition is met, the order is automatically executed at the current market price.

<details>
<summary>
&#x1F50E; CLICK HERE TO SEE HOW TO BUY PLSR USING USDT ON XEGGEX.
</summary>

<br>&emsp; ![Buying PLSR on XeggeX 01](https://i.imgur.com/GossneRl.png)
<br>&emsp; ![Buying PLSR on XeggeX 02](https://i.imgur.com/DaYJkmil.png)
</details>

## Step 4: PLSR Wallet

> [!IMPORTANT]
> * Do not use your exchange wallet address as your personal and working address;
> * An address on an exchange is for temporary use only;
> * PLSR Coin on the exchange will not earn PoS rewards;
> * Transfer your accumulated PLSR from the exchange to your personal wallet address as soon as possible.

* PLSR purchased on the exchanged will be remain in the user's PLSR address on the exchange until the user initiates a transfer from the exchange to their own wallet address running in the PLSR Discord wallet or in the PLSR Desktop wallet.

<details>
<summary>
&#x1F50E; CLICK HERE TO SEE HOW TO WITHDRAWAL PLSR FROM XEGGEX TO PLSR DESKTOP/DISCORD ADDRESS.
</summary>

<br>&emsp; ![Withdrawal PLSR from XeggeX to PLSR Desktop wallet or PLSR Discord wallet address 01](https://i.imgur.com/xaq0BhLl.png)
<br>&emsp; ![Withdrawal PLSR from XeggeX to PLSR Desktop wallet or PLSR Discord wallet address 02](https://i.imgur.com/asdm2Bvl.png)
</details>

***

# &#x1F973; Discord Events

The Discord wallet enables users to transaction PLSR Coins among one another in an easy manner because Discord participants do not need to reveal their PLSR Discord wallet addresss in order to receive PLSR Coins during Discord events. 

## Commands

> [!IMPORTANT]
> * All commands must be typed; commands will not execute if copied-and-pasted.
> * The list of commands are available in the [#slash-commands](https://discord.com/channels/937486623770296321/1067310848118378567) channel.
> * Executing these commands occurs in the [#wallets](https://discord.com/channels/937486623770296321/1067310849565413396) channel.

**/plsr-tip** _<@username> <amount>_
* Tip a user from Discord.

**/plsr-rain** _all/online/random <amount> <optional: users> <optional: minStake (default 100)>_
* (all) Tip amount divided by total user count.
* (online) Tip amount divided by active users.
* (random) Tip amount divided by random user count.

**/plsr-drop** _phrase/react <amount> <timeInSeconds> <30 letter phrase>_
* (phrase) Send coins to all users that reply with the asked phrase.
* (react) Send coins to all users that react with the asked icon.