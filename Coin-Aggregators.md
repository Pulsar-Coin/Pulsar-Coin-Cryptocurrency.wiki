# Pulsar Coin Aggregator Information

A coin aggregator website can be understood as a search engine for various cryptocurrencies. As such, aggregators collect and render information gathered from sources that include a combination of both blockchain and exchange metrics. In an effort to standardize how aggregators display data about Pulsar Coin, the team created this section of the Wiki.

***

# Pulsar Coin API

The [Pulsar Coin API Explorer](https://explorer.pulsarcoin.info/api/) includes many examples and descriptions of proper URL construction for API requests. Where available, additional parameters _can_ be added to the URL to display requested information as plain text rather than as JSON as well as float rather than as integer.

_Please keep in mind that API has request rate limit. It supports query bursts and set to accept 15 requests from same IP address within 5 seconds._
_If your application requires higher request rate, please contact Coin developer team or Explorer developer team with rate limit increase request._

* [getblockcount](https://explorer.pulsarcoin.info/api/#getblockcount) -- Get current blockchain height.
* [getdifficulty](https://explorer.pulsarcoin.info/api/#getdifficulty) -- Get current blockchain difficulty.
* [getnetworkhashps](https://explorer.pulsarcoin.info/api/#getnetworkhashps) -- Get current network hash rate.
* [getconnectioncount](https://explorer.pulsarcoin.info/api/#getconnectioncount) -- Get number of explorer peer connections.
* [getcoinsupply](https://explorer.pulsarcoin.info/api/#getcoinsupply) -- Get current coin supply.
* [getmoneysupply](https://explorer.pulsarcoin.info/api/getmoneysupply) -- Get current coin supply as plain text.
* [getblockhash](https://explorer.pulsarcoin.info/api/#getblockhash) -- Get hash of block by height.
* [getblock](https://explorer.pulsarcoin.info/api/#getblock) -- Get block contents by block height or block hash.
* [getrawtransaction](https://explorer.pulsarcoin.info/api/#getrawtransaction) -- Get raw transaction contents with optional decryption.
* [getbalance](https://explorer.pulsarcoin.info/api/#getbalance) -- Get address balance.
* [getaddress](https://explorer.pulsarcoin.info/api/#getaddress) -- Get address information.
* [getaddressgroup](https://explorer.pulsarcoin.info/api/#getaddressgroup) -- Get address group information.
* [getmarketcapitalization](https://explorer.pulsarcoin.info/api/#getmarketcapitalization) -- Get latest Coin market capitalization.
* [getmarketinfo](https://explorer.pulsarcoin.info/api/#getmarketinfo) -- Get latest Coin market information.
* [getaddnodelist](https://explorer.pulsarcoin.info/api/#getaddnodelist) -- Get addnode list.

# Pulsar Coin Trading Pairs

At the present time, Pulsar Coin is chiefly traded on [XeggeX](https://xeggex.com/) and uses "PLSR" as its ticker symbol. Available on this exchange is the [XeggeX Rest API](https://xeggex.com/api) and the [XeggeX Websocket API](https://xeggex.com/wsapi).

* [XeggeX PLSR Ticker Rest API](https://api.xeggex.com/api/v2/asset/getbyticker/PLSR)
* [PLSR_USDT](https://xeggex.com/market/PLSR_USDT) -- [Rest API](https://api.xeggex.com/api/v2/market/getbysymbol/PLSR_USDT)
* [PLSR_BTC](https://xeggex.com/market/PLSR_BTC) -- [Rest API](https://api.xeggex.com/api/v2/market/getbysymbol/PLSR_BTC)
* [PLSR_LTC](https://xeggex.com/market/PLSR_LTC) -- [Rest API](https://api.xeggex.com/api/v2/market/getbysymbol/PLSR_LTC)
* [PLSR_XPE](https://xeggex.com/market/PLSR_XPE) -- [Rest API](https://api.xeggex.com/api/v2/market/getbysymbol/PLSR_XPE)

# Pulsar Coin Links

* explorer -- https://explorer.pulsarcoin.info/
* explorerTxid -- https://explorer.pulsarcoin.info/tx/?txid=%txid%
* explorerAddress -- https://explorer.pulsarcoin.info/api/getaddress/?address=%addr%
* website -- https://www.pulsarcoin.info
* whitepaper -- https://drive.google.com/file/d/1PNd9VrxJqK3qUKYHVzck79Aw82E-CLt-/view?pli=1
* linktree -- https://linktr.ee/teampulsarcoin
* twitter -- https://twitter.com/TeamPulsarCoin
* github -- https://github.com/Pulsar-Coin/Pulsar-Coin-Cryptocurrency/releases
* discord -- https://discord.com/invite/VuDakSctNX
* telegram -- NA
* reddit -- NA
* facebook -- NA
* youtube -- https://www.youtube.com/@TeamPulsarCoin
* bitcointalk -- https://bitcointalk.org/index.php?topic=5383700.0
* auto exchange pool -- https://miningpools.pro

# Pulsar Coin Tokenomics

From our [Pulsar Whitepaper](https://drive.google.com/file/d/1PNd9VrxJqK3qUKYHVzck79Aw82E-CLt-/view?pli=1), pp.14-15:

* Coin Name: Pulsar Coin
* Ticker: PLSR
* Total supply: 500,000,000 (500 Million PLSR)
* Team premined supply: 50,000,000 (50 Million PLSR | 10%)
* Launch supply: 450,000,000 (450 Million PLSR | 90%)
* Block Maturity: 41
* Curvehash (PoW) block time: 187 seconds
* MinotaurX (PoW) block time: 125 seconds
* Staking (PoS) block time: 75 seconds
* Average block time: 38 seconds
* Difficulty time: 2,304 blocks
* Block reward: 45 PLSR
* Daily Emissions: 100,000 PLSR
* P2P Port: 5995
* RPC Port: 5996
* Halving period: 2,500,000 blocks (PoW Mined) (~5.85 yrs)
* Total PoW + PoS reward phase: 202.2 yrs

# Pulsar Coin Images

***

We have made a wide range of [Pulsar Coin Images](https://github.com/Pulsar-Coin/Pulsar-Coin-Cryptocurrency/tree/main/Pulsar-Coin-Information-Package) available in our GitHub. However, for the sake of display consistency across both exchanges and aggregators, please use our [Pulsar Blue Transparent Icon](https://github.com/Pulsar-Coin/Pulsar-Coin-Cryptocurrency/tree/main/Pulsar-Coin-Information-Package/Pulsar%20Coin%20Favicons/Blue%20Transaprent%20Favicon).

![16x16](https://github.com/Pulsar-Coin/Pulsar-Coin-Cryptocurrency/blob/main/Pulsar-Coin-Information-Package/Pulsar%20Coin%20Favicons/Blue%20Transaprent%20Favicon/favicon-16x16.png?raw=true) ![32x32](https://github.com/Pulsar-Coin/Pulsar-Coin-Cryptocurrency/blob/main/Pulsar-Coin-Information-Package/Pulsar%20Coin%20Favicons/Blue%20Transaprent%20Favicon/favicon-32x32.png?raw=true) ![192x192](https://github.com/Pulsar-Coin/Pulsar-Coin-Cryptocurrency/blob/main/Pulsar-Coin-Information-Package/Pulsar%20Coin%20Favicons/Blue%20Transaprent%20Favicon/android-chrome-192x192.png?raw=true) ![512x512](https://github.com/Pulsar-Coin/Pulsar-Coin-Cryptocurrency/blob/main/Pulsar-Coin-Information-Package/Pulsar%20Coin%20Favicons/Blue%20Transaprent%20Favicon/android-chrome-512x512.png?raw=true) ![192x192](https://github.com/Pulsar-Coin/Pulsar-Coin-Cryptocurrency/blob/main/Pulsar-Coin-Information-Package/Pulsar%20Coin%20Favicons/Blue%20Transaprent%20Favicon/android-chrome-192x192.png?raw=true) ![32x32](https://github.com/Pulsar-Coin/Pulsar-Coin-Cryptocurrency/blob/main/Pulsar-Coin-Information-Package/Pulsar%20Coin%20Favicons/Blue%20Transaprent%20Favicon/favicon-32x32.png?raw=true) ![16x16](https://github.com/Pulsar-Coin/Pulsar-Coin-Cryptocurrency/blob/main/Pulsar-Coin-Information-Package/Pulsar%20Coin%20Favicons/Blue%20Transaprent%20Favicon/favicon-16x16.png?raw=true) 

***

# About Pulsar Coin
### Fast and Secure Savings Coin with 4x Security

Since its debut on Janurary 28, 2022, Pulsar Coin ("PLSR") has innovated to be a _Fast and Secure Savings Coin_ on its own blockchain. At the present time, Pulsar uses _**three**_ different mechanisms across both CPUs and GPUs to secure its blockchain: Proof-of-Work (PoW)-Curvehash, PoW-MinotaurX, and Proof-of-Stake (PoS). An additional mechanism using **Masternodes** will soon add a **_fourth_** layer of consensus to the Pulsar blockchain, further enhancing both security and confidence. **Pulsar's goal is to be a Fast and Secure Savings Coin with 4x Security.** As a savings coin, Pulsar stands to provide a postitive return on investment to its holders who stake their balance in their wallet as well as expand its reputation as an excellent store of value. Pulsar Coin offers both a Windows/Linux desktop wallet and a community wallet accessible in the official Pulsar Discord. In other words, participation in the Pulsar Ecosystem does not necessarily require a wallet to be running on your computer as any Discord member is able to generate a unique address on the Pulsar blockchain and conduct regular transactions using the Discord interface. PoW miners using the Pulsar Auto Exchange Pool effectively become exchange traders who further help support Pulsar's price on traditional exchanges with their mining effort: price support for PLSR increases as more miners contribute more hashrate to the autoexchange pool after appropriate mining software configuration.

***

# Pulsar Aggregator Links

* CoinGecko -- https://www.coingecko.com/en/coins/pulsar-coin
* CoinMarketCap -- SOON 
* Cryptorank -- SOON
* CoinPaprika -- https://coinpaprika.com/coin/plsr-pulsar-coin/
* Blockspot.io -- https://blockspot.io/coin/pulsar-coin/
* Coincodex -- https://coincodex.com/crypto/pulsar/
* LiveCoinWatch -- https://www.livecoinwatch.com/price/PulsarCoin-PLSR
* CoinMarketLeague -- https://coinmarketleague.com/coin/pulsarcoin
