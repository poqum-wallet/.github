<p align="center">
  <img src="images/poqum-owl.png" alt="Poqum Wallet owl mark" width="180">
</p>

<h1 align="center">Poqum Wallet</h1>

<p align="center"><strong>A Bitcoin wallet built around post-quantum vaults.</strong></p>

Poqum is an open-source browser wallet for creating and spending Bitcoin vaults secured with **PQSB (Practical Quantum-Safe Bitcoin)** signatures. The project explores a different way to protect Bitcoin funds if large-scale quantum computers become practical. No such computer exists today.

## What Poqum does

- Creates PQSB vaults from a locally generated wallet and recovery phrase.
- Lets you fund a vault, check its balance and activity, and sign a spend in the browser.
- Supports Bitcoin Mainnet and Testnet 4; Testnet 4 is selected by default.
- Encrypts wallet data locally and supports encrypted wallet backups.
- Runs as a Chrome extension, with a Rust cryptographic engine compiled to WebAssembly.

Vault addresses are single-use: create a fresh address for each deposit. Balance and transaction lookups use public Bitcoin explorer services, which can see queried addresses and your IP address. Review the [privacy policy](https://github.com/poqum-wallet/Poqum/blob/main/PRIVACY.md) before use.

## Get started

- [Visit the Poqum website](https://poqum-wallet.github.io/)
- [Install Poqum from the Chrome Web Store](https://chromewebstore.google.com/detail/poqum-wallet/foecacbmlldabljpgcafmkomhikmipco)
- [Explore the source code](https://github.com/poqum-wallet/Poqum)
- [Read the wallet documentation](https://github.com/poqum-wallet/Poqum#readme)
- [Ask a question or report an issue](https://github.com/poqum-wallet/Poqum/issues)

> Verify the selected network and transaction details before signing; never use a recovery phrase on a site or app you do not trust.
