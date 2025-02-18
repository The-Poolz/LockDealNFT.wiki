# Jun 25, 2024 v1.0.4

> **Updated **@openzeppelin/contracts** to version `^5.0.2`.**


* **Commit:** [`ff85de2`](https://github.com/The-Poolz/LockDealNFT/commit/ff85de2c98bf8b886e9ea326d81098499f4ff7a1)
* **Deployment version:** `1.3`
* **Release:** [`link`](https://github.com/The-Poolz/LockDealNFT/releases/tag/v1.0.4)

# Jun 18, 2024 v1.0.2
> **Removed AdvancedProviders from LockDealProvider repo.**

In this version, **AdvancedProviders (RefundProvider, CollateralProvider, and Builders)** were moved to a separate repository, resulting in a change to the import path.

> **Updated **Ironblocks** to version `1.0.13`.**

After the **Ironblocks** update, a **Stack Too Deep** error occurred in the contracts. This issue was fixed in the `split` function by removing the `firewallProtectedSig` modifier. Additionally, previous versions of **Ironblocks** had a compiler version limitation that prevented upgrades beyond `^0.8.19`. This limitation has now been removed.

* **Commit:** [`13f36ce`](https://github.com/The-Poolz/LockDealNFT/commit/13f36ce571dae97bbaddbafea986f6c4c488dc60)
* **Deployment version:** `1.2`
* **Release:** [`link`](https://github.com/The-Poolz/LockDealNFT/releases/tag/v1.0.2)

# Dec 14, 2023 v0.9.1-ironblocks
> **Added **Ironblocks** `Modular Security Layer`.**
* **Commit:** [`da8b1a0`](https://github.com/The-Poolz/LockDealNFT/commit/da8b1a0f1bb14cbf160bb716bd7192584804ad1e)
* **Deployment version:** `1.1`
* **Release:** [`link`](https://github.com/The-Poolz/LockDealNFT/releases/tag/v0.9.1-ironblocks)

# Nov 7, 2023 v0.9.1 (Classic Version)

> **First release version. :tada:**

This update also marks **Telos** as the first blockchain we’ve deployed to.

* **Commit:** [`06c67de`](https://github.com/The-Poolz/LockDealNFT/commit/06c67de5074086cb06da520549f69039eb6841cb)
* **Deployment version:** `1`
* **Release:** [`link`](https://github.com/The-Poolz/LockDealNFT/releases/tag/v0.9.1)
*  **Audit report:** [`link`](https://docs.google.com/document/d/18XSwsKKbHpLCr4MQNZe8nZSWHnG6aExtb57R5uzQ3Us/edit)
