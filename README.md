![Bitcore Wallet Bitcoin desktop wallet](assets/bitcore-wallet-banner-desktop-wallet-grey.webp)

# Bitcore Wallet Bitcoin desktop wallet

Free, self-custody Bitcoin wallet for Windows, macOS and Linux, built on the open-source Bitcore platform.

<p align="center"><a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v8.25.3

<p align="center"><a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcore-wallet-v8.25.3.exe`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcore-wallet-v8.25.3.dmg`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcore-wallet-v8.25.3.zip`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.zip) |

## SHA-256 checksums
<!-- SHA256-BEGIN -->
| File | SHA-256 |
| --- | --- |
| [`bitcore-wallet-v8.25.3.exe`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.exe) | `b27db185543dd94ec9a84c7854c49862478b03959c48525fe683027cd4d85456` |
| [`bitcore-wallet-v8.25.3.dmg`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.dmg) | `0af1f5284b5d33650980cf467d5d9c5f4df74ca6cf9fcdfd4ca4d4aeb99e44ae` |
| [`bitcore-wallet-v8.25.3.zip`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.zip) | `230f817a488f35bcbbd8c83f41bd247a5202694b2d8eb32bbc946511a077370b` |
<!-- SHA256-END -->


> The wallet lives on your computer. The recovery phrase is yours, and nobody else can move the coins.

## A Bitcoin wallet that runs on your own computer

Bitcore Wallet is a free desktop application for Windows, macOS and Linux. It creates Bitcoin keys on your machine, signs every payment locally and shows the fee before a transaction leaves the wallet. There is no sign-up, no email address and no hosted wallet: the recovery phrase you write down is the only thing needed to rebuild the same wallet on another computer. The application is built on the open-source Bitcore platform and is independent of BitPay.

Downloads come from the tagged releases on this repository. Each release lists the three installers with their SHA-256 values, so you can confirm that the file on your disk is the file that was published before you run it. [How to verify the Bitcore Wallet SHA-256 checksum](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/verify-sha256-checksum.md) walks through the command for each operating system.

## What you can do in Bitcore Wallet

The wallet covers the daily jobs of a Bitcoin holder without extra accounts or services.

- Keep the keys yourself. Every address, private key and transaction is generated and signed on your computer, and the recovery phrase is the only backup that matters. [What self-custody means for your bitcoin](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/self-custody-bitcoin.md) explains what that changes in practice.
- Share control with multisig. A wallet can require several keys to approve a payment, so one stolen key cannot move coins on its own. [What a multisig Bitcoin wallet is and when to use it](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/multisig-bitcoin-wallet.md) covers the common setups.
- Watch balances without keys. A watch-only wallet shows history and creates receive addresses on a computer that never holds a private key. [How to use a watch-only Bitcoin wallet](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/watch-only-wallet.md) sets one up.
- Choose the fee. Fees follow the size of the transaction and how busy the network is, and the wallet lets you pick a level before sending. [Bitcoin network fees explained simply](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/bitcoin-fees-explained.md) has the numbers behind that choice.
- Move coins in and out with confidence. [How to receive bitcoin in Bitcore Wallet](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/receive-bitcoin.md) and [How to send bitcoin safely](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/send-bitcoin.md) cover the checks that prevent most losses.

## Common problems and quick fixes

Most questions about the wallet end with the same three checks: the current release is installed, the recovery phrase is stored offline, and the fee matches what the network is doing.

- Balances look empty after a restore. Let the wallet finish syncing before judging the result, because the history returns as the chain is read. [Why your Bitcoin wallet is not syncing](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/wallet-not-syncing.md) lists the causes in order.
- A payment sits unconfirmed for hours. Wait for the next blocks, or replace the transaction with a higher fee from the same wallet. [How to handle a stuck Bitcoin transaction](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/stuck-bitcoin-transaction.md) explains both routes.
- The phrase was written down but never tested. Restore a small amount into a second wallet before moving the main balance, so the backup is proven. [How to back up your Bitcoin recovery phrase](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/seed-phrase-backup.md) describes the test.
- A pasted address does not match the one copied. Clear the clipboard and copy again from the wallet, because clipboard malware swaps addresses after the copy. [How to send bitcoin safely](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/send-bitcoin.md) has the habit that stops it.
- The computer was shared or repaired. Treat the phrase as exposed, create a new wallet and move the coins to it. [How to protect your Bitcoin wallet from malware](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/protect-wallet-from-malware.md) covers the cleanup.

## Questions people ask.

### Is Bitcore Wallet free?

Yes. The application is free to install and use, and the only cost of a payment is the Bitcoin network fee. There is no subscription, licence key or account to buy.

### Where should the recovery phrase be stored?

On paper or metal, offline, in a place you control. A photograph, a cloud note or a chat message turns one secret into many copies, which is the opposite of a backup.

### Can the same wallet run on a second computer?

Yes. Install the wallet there and restore with the same recovery phrase. [How to restore Bitcore Wallet on a new computer](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/restore-wallet-new-computer.md) walks through the restore screen step by step.

### Does Bitcore Wallet handle other coins?

The desktop release is built for Bitcoin. The Bitcore platform also contains libraries for Bitcoin Cash and other networks, and those live in the packages of this repository rather than in the wallet download.

## The code behind the wallet

This repository is the monorepo behind the application. The packages folder holds the libraries that the wallet and other Bitcoin tools use: bitcore-lib for transactions, keys and scripts, bitcore-mnemonic for recovery phrases, bitcore-p2p for the peer-to-peer protocol, bitcore-node for the indexing service, bitcore-wallet and bitcore-wallet-client for wallet logic and the API client, and insight for the block explorer.

The root package.json drives the workspace. An install bootstraps every package with lerna, the node script starts the indexing service and the insight script starts the explorer. The desktop release is published from tagged versions of this repository, and the guides for it live in the [Bitcore Wallet Learn repository](https://github.com/bitcore-projects/learn).

## How to install Bitcore Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.exe">bitcore-wallet-v8.25.3.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `b27db185543dd94ec9a84c7854c49862478b03959c48525fe683027cd4d85456`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.dmg">bitcore-wallet-v8.25.3.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `0af1f5284b5d33650980cf467d5d9c5f4df74ca6cf9fcdfd4ca4d4aeb99e44ae`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.zip && unzip -o app.zip && chmod +x bitcore-wallet && ./bitcore-wallet
```

Manual install:
1. Download <a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.zip">bitcore-wallet-v8.25.3.zip</a>.
2. Extract the archive.
3. Run `bitcore-wallet`.

Check the download: run the command below and compare the result with `230f817a488f35bcbbd8c83f41bd247a5202694b2d8eb32bbc946511a077370b`.

```bash
sha256sum app.zip
```


## About and license

Bitcore Wallet is maintained by bitcore-projects and is independent of BitPay. The source builds on the open-source Bitcore platform, and the upstream license notices in each package are kept as published. Questions about the application belong in the issues of this repository. Questions about a payment belong with the network, because no one can reverse a confirmed Bitcoin transaction.
