Test: Sending to P2SH address from Gemmer and receiving from another wallet and then spend from the said wallet.

```
Date: 2023-APR-11
Reported by: wellenreiter
Coin: feathercoin
Wallet: feathercoin qt
Wallet type: singlecoin
Wallet platform: Linux
P2SH recipient address status: success
```

```
Date: 2023-APR-06
Reported by: sunnyking
Coin: artbyte
Wallet: N/A
Wallet type: N/A
Wallet platform: N/A
P2SH recipient address status: disabled in Gemmer 0.4.19+ per coin team request
```

```
Date: 2020-DEC-13
Reported by: aardvark
Coin: primecoin mainnet
Wallet: primecoin Core version v0.1.3xpm-5-g713ef1819
Wallet type: singlecoin
Wallet platform: Ubuntu 18.04.1
P2SH recipient address status: success
```

```
Date: 2020-DEC-13
Reported by: sunnyking
Coin: bitcoin
Wallet: Coinomi v1.20.0
Wallet type: multicoin
Wallet platform: Android 7.0
P2SH recipient address status: success (tested with coinomi compatibility address type)
```

```
Date: 2020-DEC-13
Reported by: sunnyking
Coin: peercoin
Wallet: Satoshi:0.16.3/Peercoin:0.9.0(v0.9.0.0-1cbefe44d Strider)
Wallet type: singlecoin
Wallet platform: Ubuntu 20.04.1 LTS (GNU/Linux 5.4.0-1029-aws x86_64)
P2SH recipient address status: success
```

```
Date: 2020-DEC-12
Reported by: aardvark
Coin: primecoin testnet
Wallet: primecoin Core version v0.1.3xpm-3-g5ca523316-dirty
Wallet type: singlecoin
Wallet platform: Ubuntu 18.04.5 LTS
P2SH recipient address status: success
```

```
Date: 2020-DEC-12
Reported by: CryptoStan
Coin: artbyte
Wallet: ArtByte Core version v0.16.1.0 (64-bit)
Wallet type: singlecoin
Wallet platform: windows
P2SH recipient address status: success
```

### How to perform P2SH recipient test

Daemon instructions (example peercoin):
```
peercoin-cli addmultisigaddress 2 "[\"PeercoinP2pkhAddress1\",\"PeercoinP2pkhAddress2\"]"
```
Using two addresses from the same daemon wallet for `PeercoinP2pkhAddress1` and `PeercoinP2pkhAddress2` would allow the multisig coins to be spent from the daemon wallet. Test is first send from Gemmer to the multisig address, then send the received coin from the daemon wallet back to Gemmer.