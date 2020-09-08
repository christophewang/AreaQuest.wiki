# Overview

The following documentation describes the folder structure of the lib/crypto and also can be used as a quick reference on how to add a new coin support into the Ballet app.

First of all, adding a new coin into the Ballet app means that users will be able to create a valid signed transaction given the correct data (eg. coin’s specific parameters, amount, private key… ) and be able to send it out, so far Ballet has 3 features using that which are “Send”, “Import” and “Exchange”.
In most cases, we can separate a coin into 2 categories: an UTXO model blockchain or an Account model blockchain.

For example, in app v1.12.5, we support the following coins:

* UTXO model blockchains:
BTC, BCH, BSV, BTG, BCD, LTC, DOGE, DASH, QTUM, RVN, ZEC, USDT_BTC, DGB

* Account model blockchains:
XRP, ETH, ERC20, ETC, BNB, TRX, ATOM

***

# Library description
We can separate the lib/crypto folder into 3 main parts:

1. common folder
“common” is the CORE folder for the ECDSA private key logic and also transaction builder for UTXO model blockchain, as well as different BIP implementations. BIP38 code for decrypting EPK+Passphrase can also be found here. One thing to note is that some codes originated from the bitcoin_flutter library which itself is inspired by the bitcoinJS library.

![common folder](https://i.imgur.com/ZJT75aQ.png?1)

2. [COIN] folder
[COIN] folders contain the functions and logic specific for that coin. Usually, we only have 2 files:
signer.dart for the transaction building and signing
address.dart for the address computation and verification

![coin folder](https://i.imgur.com/ES4Wt1n.png?1)

3. Helper/Utils files
- networks.dart contains the information specific for each coins’ blockchain
- transaction.dart is the entry point for creating a transaction called during the send flow
- address_utils.dart contains all the helper functions related to the coins’ addresses
- crypto_utils.dart contains a set a cryptographic functions such as hashing, used very often for transaction signing or address computation

![helper file](https://i.imgur.com/bOxLDcE.png?1)

***

# How to support a new coin ?

As previously mentioned, adding a new coin will be different each time depending on the coins’ blockchain properties. But we can distinguish 2 main categories, UTXO model blockchain and Account model blockchain. 

#### To simplify things, let’s take DigiByte (DGB) as an example and see how we can add it: 

## 1. Network information

First thing we want to do is to set the network information which are specific to the coin. Very often, we can find this information in the official documentation or in a wallet implementation of that coin.

For an UTXO model blockchain, we have those required fields 
| Field | Description |
| --- | --- |
| wif | version byte prefix of the private key |
| pubKeyHash | used for the computation of Pay-to-PubKey-Hash (P2PKH) address from the public key. (e.g. Bitcoin address starting with ‘1’) |
| scriptHash | used for the computation of Pay-to-Script-Hash (P2SH) address from the public key (e.g. Bitcoin address starting with ‘3’) |
| bech32 | prefix used for the computation of bech32 addresses (e.g. Bitcoin address starting with ‘bc’) |
| bip32 | version byte for BIP32 extended public and private keys used for Import Mnemonic |

DigiByte Network information (File: crypto/networks.dart)
```
final NetworkType digibyte = NetworkType(
  pubKeyHash: 0x1e,
  scriptHash: 0x3f,
  wif: 0x80,
  bech32: 'dgb',
  bip32: Bip32Type(
    public: 0x0488b21e,
    private: 0x0488ade4,
  ),
);
```

***

2. Address functions (File: [COIN]/address.dart)

For most coins, we want to have at those 2 functions, compute the address from the public key and validate the address.
Those 2 functions are used extensively in other helper classes.






3. Transaction building and signing (File: [COIN]/signer.dart)

This part will be very different depending on if we’re integrating a UTXO model blockchain or an Account model blockchain.
All the transaction data will be sent here to build or serialize the transaction and then sign it using the private key corresponding to that coin’s address.

Generally speaking, we will need those data to create a valid transaction:
-Network information
-Private Key
-Destination address
-Amount
-Fee
-Coin’s specific data (e.g. Bitcoin: UTXO, Ethereum: nonce, Binance: MEMO ….)




Helper Classes

File: crypto/address_utils.dart


File: crypto/transaction.dart
File: config/tx_ability.dart

Add the coin to the supported coin list. 

Unit tests


Test/crypto/[COIN]/address_test.dart
Write the unit tests to check that the address validation is correct
Test/crypto/[COIN]/signer_test.dart
Write the unit tests to check that the transaction building and signing is correct



References



***

***
