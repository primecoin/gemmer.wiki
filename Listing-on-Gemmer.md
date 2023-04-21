### How to List on Gemmer

Listing on Gemmer is _FREE_ for all crypto projects. The goal of Project Gemmer is to help out startup crypto projects.

Requirements for listing:

* Project must be able to maintain its own reasonably reliable ElectrumX service for bitcoin-derived architecture or equivalent services for other architectures if applicable. The multi-coin ElectrumX repo is currently at:
https://github.com/spesmilo/electrumx

* For listing please provide one or multiple Primecoin addresses for the coin's team to receive fees in primecoins. Also specify an average send fee the team will charge on the listing coin's users. For reference, Primecoin team currently charges 1 primecoin per Primecoin sendout on average in Gemmer. The send fee is not charged for each send transaction, instead it is charged in a lumpsum amount.

* Gemmer also needs a permanent discord invitation from the listing coin's community leader.

The following is a sample coin specification format for listing:

```
BRAND: "primecoin"
SYMBOL: "XPM"
P2PKH_VERSION: 0x17          # p2pkh address version
P2SH_VERSION: 0x53           # p2sh address version
WIF_VERSION: 0x97            # wif private key version
DECIMAL_SCALE: 8             # defines the smallest coin unit satoshi
DUST: 25000000               # minimum txout value in satoshi
BYTE_FEE: 100000             # transaction fee per byte in satoshi
KILO_FEE: 0                  # if using older kilo byte transaction fee policy
ELECTRUMX: ["electrumx.primecoin.org"]    # servers

AVERAGE_DEV_FEE: 1.0         # average send fee charged by coin dev, in primecoin
LUMPSUM_DEV_FEE: 7.0         # pick a favorite number between 5~9
ADDRESS_DEV_FEE: ["A..."]    # dev fee addresses (primecoin address only)

DISCORD_INVITATION: "..."    # permanent invitation by coin community leader
```

### Listed/Supported Coins and Tokens

```
BRAND               SUPPORT SINCE       NETWORK NAME
testnet primecoin   17 Oct 2020         Testnet (migrated 21 Nov 2020)
primecoin           17 Oct 2020         Primecoin
peercoin            17 Oct 2020         Peercoin
lynx                22 Oct 2020         Lynx
terracoin           05 Nov 2020         Terracoin
bitcoin             06 Nov 2020         Bitcoin
digitalcoin         11 Nov 2020         Digitalcoin
unobtanium          13 Nov 2020         Unobtanium
novacoin            13 Nov 2020         Novacoin
testnet v systems   20 Nov 2020         Testnet (migrated 21 Nov 2020)
vanillacash         25 Nov 2020         Vanillacash aka Vcash
testnet peercoin    25 Nov 2020         Testnet
zetacoin            29 Nov 2020         Zetacoin
unitus              29 Nov 2020         Unitus
auroracoin          01 Dec 2020         Auroracoin
denarius            02 Dec 2020         Denarius
v systems           09 Dec 2020         V Systems 
artbyte             12 Dec 2020         Artbyte
infiniloop          16 Jan 2021         InfiniLooP
vgan                01 Mar 2021         Vgan Token / V Systems
wayawolfcoin        05 Mar 2021         Wayawolfcoin
diminutivecoin      17 Mar 2021         Diminutivecoin
blockdesk           31 Mar 2021         BlockDesk Token / V Systems
globalboost-y       02 Jul 2021         GlobalBoost-Y (support ended April 2023)
valorycoin          14 Sep 2021         Valory Go / V Systems
fckbankscoin        04 May 2022         Fckbankscoin
vcloud usd          09 Jan 2023         VCloud USD Token / V Systems
feathercoin         27 Mar 2023         Feathercoin
```