# Mar 13, 2025
> **Added immutable support for `SimpleProviders`: `DealProvider`, `LockDealProvider`, and `TimedDealProvider`**

After each withdrawal or split, if any tokens remain, the user will receive a new `NFT`. Every change in amount requires a new immutable `NFT`.

* **Version:** `1.4`

* **Commit:** [`c5aa1e5`](https://github.com/The-Poolz/LockDealNFT/commit/c5aa1e537c50d0ef45b4645f99295730dfd81ed9)

* **Release:** [`link`](https://github.com/The-Poolz/LockDealNFT/releases/tag/v1.0.6)

# Feb 17, 2025
> **Removed past-time `startTime` parameter restriction from `LockDealProvider` and `TimedDealProvider`**

This change allows `DispenserProvider` to use `dispenseLock` with a past timestamp, eliminating the need to recreate assets

* **Version:** `1.4`

* **Commit:** [`153315a`](https://github.com/The-Poolz/LockDealNFT/commit/153315af690619848a1ce321f67ae2b3cd6bcc82)

* **Release:** [`link`](https://github.com/The-Poolz/LockDealNFT/releases/tag/v1.0.5)

# Jun 25, 2024 

> **Updated **@openzeppelin/contracts** to version `^5.0.2`.**

This update introduced breaking changes due to the **OpenZeppelin** integration: 
1) Minting and burning are now handled by **`_update`**.
2) The **`_exists`** function was removed. Replaced by **`_ownerOf(tokenId) != address(0)`**.
3) **`_transfer`**, **`_mint`**, and **`_burn`** are no longer **virtual**.

* **Version:** `1.3`

* **Commit:** [`ff85de2`](https://github.com/The-Poolz/LockDealNFT/commit/ff85de2c98bf8b886e9ea326d81098499f4ff7a1)

* **Release:** [`link`](https://github.com/The-Poolz/LockDealNFT/releases/tag/v1.0.4)

<details>
  <summary><b>Strapi Names</b></summary>

  - **`LockDealNFT@1.0.4`**
  - **`DealProvider@1.0.4`**
  - **`LockDealProvider@1.0.4`**
  - **`TimedDealProvider@1.0.4`**

</details>


# Jun 18, 2024 
> **Removed AdvancedProviders from LockDealProvider repo.**

In this version, **AdvancedProviders (RefundProvider, CollateralProvider, and Builders)** were moved to a separate repository, resulting in a change to the import path.

> **Updated **Ironblocks** to version `1.0.13`.**

After the **Ironblocks** update, a **Stack Too Deep** error occurred in the contracts. This issue was fixed in the `_split` function by removing the `firewallProtectedSig` modifier. Additionally, previous versions of **Ironblocks** had a compiler version limitation that prevented upgrades beyond `^0.8.19`. This limitation has now been removed.

* **Version:** `1.2`
* **Commit:** [`13f36ce`](https://github.com/The-Poolz/LockDealNFT/commit/13f36ce571dae97bbaddbafea986f6c4c488dc60)
* **Release:** [`link`](https://github.com/The-Poolz/LockDealNFT/releases/tag/v1.0.2)

<details>
  <summary><b>Strapi Names</b></summary>

  - **`LockDealNFT@1.0.2`**
  - **`DealProvider@1.0.2`**
  - **`LockDealProvider@1.0.2`**
  - **`TimedDealProvider@1.0.2`**

</details>

# Dec 14, 2023 
> **Added **Ironblocks** `Modular Security Layer`.**

* **Version:** `1.1`
* **Commit:** [`da8b1a0`](https://github.com/The-Poolz/LockDealNFT/commit/da8b1a0f1bb14cbf160bb716bd7192584804ad1e)
* **Release:** [`link`](https://github.com/The-Poolz/LockDealNFT/releases/tag/v0.9.1-ironblocks)

<details>
  <summary><b>Strapi Names</b></summary>

  - **`LockDealNFT@0.9.1-ironblocks`**
  - **`DealProvider@0.9.1-ironblocks`**
  - **`LockDealProvider@0.9.1-ironblocks`**
  - **`TimedDealProvider@0.9.1-ironblocks`**

</details>

# Nov 7, 2023 (Classic Version)

> **First release version. :tada:**

This update also marks **Telos** as the first blockchain we’ve deployed to.

* **Commit:** [`06c67de`](https://github.com/The-Poolz/LockDealNFT/commit/06c67de5074086cb06da520549f69039eb6841cb)
* **Version:** `1`
* **Release:** [`link`](https://github.com/The-Poolz/LockDealNFT/releases/tag/v0.9.1)
*  **Audit report:** [`link`](https://docs.google.com/document/d/18XSwsKKbHpLCr4MQNZe8nZSWHnG6aExtb57R5uzQ3Us/edit)

<details>
  <summary><b>Strapi Names</b></summary>

  - **`LockDealNFT@0.9.1`**
  - **`DealProvider@0.9.1`**
  - **`LockDealProvider@0.9.1`**
  - **`TimedDealProvider@0.9.1`**

</details>
