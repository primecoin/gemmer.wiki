# Gemmer
Minimalist multi-wallet by Primecoin Project and Crane Square

### FAQ

**How to switch to another coin?**

Hold the coin button for longer than one second until the coin selection menu shows. The coin button serves two purposes, the other being manual refresh of balance and recent transactions.

Alternatively, type the coin's name in lower case into the amount input box.

**How to back up private key?**

Starting 0.2.18 private keys can now be exported. To access this functionality, double tap on address QRcode to enter the full screen QRcode view. _Double tap_ on the key button to enter private key export view. Then take a picture of the screen with another (preferably cold) smartphone or camera.

We strongly recommend Gemmer users to practice key backup as soon as the address is in active use. Each active address needs to be backed up independently.

**What's gem?**

Gem is another name for primecoin in gemmer. The gems amount deducted on transaction display are actual primecoins, charged on behalf of each listed coin's developer team. The gem transactions can be seen at the primecoin screen, as primecoin transactions.

**Why am I charged gems for sending transactions?**

The gems are charged on behalf of each listed coin's development team and facilitate the coin teams to provide better wallet service as well as cover cost of development.

**Why are gems charged on some transactions but not others?**

Gems are charged as a luck draw based on an average gem fee specified by listed coin's development team. It's done in this fashion to reduce overall cost of gem transactions on users and developers.

**I deleted gemmer app for update, can I get my coins back?**

Never uninstall/delete gemmer app unless you are 100% sure the wallet is emptied and you don't want to preserve the keys. Android deletes/destroys wallet data on uninstallation or deletion of app. Please keep in mind that gemmer wallet keys live in your smartphone only.

To install an update to gemmer, you should NEVER uninstall or delete existing gemmer app by yourself. Android will ask you to confirm the update to existing gemmer app.

**Why does gemmer vibrate?**

Vibration is a feedback from gemmer to indicate that it has successfully contacted server for refresh or send.

**Got the prompt to deposit primecoins for send fee, but I don't have any and need to send my coins right now?**

You can always send the entire balance in a hurry. Sending entire balance is waived of gem fee.

On the other hand, if you are short of gems, feel free to ask some in the gemmer channel of Primecoin Discord.

**Where to find help?**

Join us for community discussion and technical support at channel gemmer of the Primecoin discord:
https://discord.gg/Q8Q7edcy6x

### Listed/Supported coins:

As of release 0.2.18:

* Primecoin
* Peercoin
* Lynx
* Terracoin
* Bitcoin
* Digitalcoin
* Unobtanium
* Novacoin
* Vanillacash
* Zetacoin
* Unitus
* Auroracoin

### Tentative Roadmap for Gemmer

* Q4 2020 - 0.2: qr scan, backup private key, v systems support
* Q1 2021 - 0.3: backup mnemonic
* Q2 2021 - 0.4: sweep private key
* Q3 2021 - 0.5: multiple address support up to 5 addresses per coin
* Q4 2021 - 0.6: high security cold wallet with up to 5 cold addresses per coin

### Supported Android Phones

* Only **64-bit** phones are supported by Gemmer.
* Some phones have 64-bit hardware but for various reasons were shipped with 32-bit Android OS by manufactures. These phones are not truly 64-bit and are thus NOT supported.

A partial list of **unsupported** phones with 64-bit processors but 32-bit Android OS:
* 2019 - _BLU_ View 1, _Huawei_ Y5, _LG_ K20, _Moto_ E6, G7 Play, _Samsung_ A10, A10e, _Xiaomi_ Redmi 7a, Redmi 8a
* 2018 - _Alcatel_ Raven LTE, TCL A1, TCL LX, _LG_ Aristo 2 Plus, K11+, K30, Phoenix 4, Q7+, Rebel 4, Stylo 4, _Moto_ E5, E5 Play, E5 Plus, G6, G6 Play, _Samsung_ A6, A6+, J2, J3 Orbit, J4, J4 Core, J4 SM-J400M, J6, J7 Crown, J7 Prime 2, J7 Star, J8, _Xiaomi_ Redmi 6, Redmi 6a, Redmi S2
* 2017 - _LG_ Q6, _Moto_ E4, E4 Plus, G5, G5 Plus, G5s Plus, Z2 Play, _Samsung_ A3, J3, J3 Luna Pro, J3 Pro, J7, J7 Nxt SM-J701F, J7 Prime SM-J727T, XCover 4
* 2016 - _Alcatel_ Pop 4+, _BLU_ R1 HD, _Fairphone_ 2, _Lenovo_ K6, K6 Note, K6 Power, _LG_ K8, X Power, _Moto_ G4, G4 Play, G4 Plus, Z Play, _Samsung_ A3, A5, J3 V, J5, J7 Prime, J710, _Sony_ Xperia E5, _Xiaomi_ Redmi 4a

### Listing on Gemmer

Listing on Gemmer is FREE for all crypto projects. The goal of Project Gemmer is to help out startup crypto projects.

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