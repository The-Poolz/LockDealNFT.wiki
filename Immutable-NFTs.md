# Immutable NFT Gas Results

In the tests, the gas price was set to **5 gwei**, and the **BNB** price was set to **$600**.

**Immutable implementation** [link](https://github.com/The-Poolz/LockDealNFT/pull/428)

# Contract addreses
**BSC testnet DealProvider address:**
```solidity
0x242efDd8Cf3835F86a1483F575a31D29FDE6e5D2
```

**`Testnet scanner`** [link](https://testnet.bscscan.com/address/0x242efdd8cf3835f86a1483f575a31d29fde6e5d2)

**BSC testnet LockDealProvider address:**
```solidity
0x9C3334f3556FF36eD267DE3735926db3108f9d2b
```

**`Testnet scanner`** [link](https://testnet.bscscan.com/address/0x9c3334f3556ff36ed267de3735926db3108f9d2b)

**BSC testnetTimedDealProvider  address:**
```solidity
0x2690A247BA4DA35A77e05183A7E99677cfA1Adf8
```

**`Testnet scanner`** [link](https://testnet.bscscan.com/address/0x2690a247ba4da35a77e05183a7e99677cfa1adf8)


### Original NFT poolIds

`DealProvider` [10689](https://testnet.bscscan.com/token/0xe42876a77108e8b3b2af53907f5e533cba2ce7be?a=10689)
, `LockDealProvider` [10690](https://testnet.bscscan.com/token/0xe42876a77108e8b3b2af53907f5e533cba2ce7be?a=10690)
, `TimedDealProvider` [10691](https://testnet.bscscan.com/token/0xe42876a77108e8b3b2af53907f5e533cba2ce7be?a=10691)

### Immutable NFT poolIds

`DealProvider` [10692](https://testnet.bscscan.com/token/0xe42876a77108e8b3b2af53907f5e533cba2ce7be?a=10692)
, `LockDealProvider` [10693](https://testnet.bscscan.com/token/0xe42876a77108e8b3b2af53907f5e533cba2ce7be?a=10693)
, `TimedDealProvider Old` [10694](https://testnet.bscscan.com/token/0xe42876a77108e8b3b2af53907f5e533cba2ce7be?a=10694)

# Split

### Deal Provider
| Description   |     gas usage |% Difference| ~USD Price | Transaction |
|----------|:-------------:|------:|------:|---:|
| **Original Split** |  `334,941` |-|1.00$|[link](https://testnet.bscscan.com/tx/0x256498ef826b7201ee7b2fbb1f48512b551e4d340d2f0adf0738b68a983c5cb6) |
| **Immutable Split** |  `509,774` |+52.2%|1.53$|[link](https://testnet.bscscan.com/tx/0x1cf1106ec569f08455d9b402ffef12ccf1278a51a3abaa8e05142044b5bde16e) | 

### Lock Deal Provider
| Description   |     gas usage |% Difference| ~USD Price | Transaction |
|----------|:-------------:|------:|------:|---:|
| **Original Split** |  `376,361` |-|1.13$|[link](https://testnet.bscscan.com/tx/0x9868b72c8f6e40ca6e95a945ba624830645a9d4fc9331118583f5492f1a974f9) |
| **Immutable Split** |  `575,834` |+53.0%|1.73$|[link](https://testnet.bscscan.com/tx/0x43406983daaf1d49c7ffb8d1cc1cfed266013838c62f6d8cfd7db3b97fdda182) | 

### Timed Deal Provider
| Description   |     gas usage |% Difference| ~USD Price | Transaction |
|----------|:-------------:|------:|------:|---:|
| **Original Split** |  `449,789` |-|1.35$|[link](https://testnet.bscscan.com/tx/0x98ccb2da435dd91ec45b7d540c409b2ec5fd88fc5a48a4cc002c6a74051fe503) |
| **Immutable Split** |  `715,566` |+59.1%|2.15$|[link](https://testnet.bscscan.com/tx/0x7b993053c82ef27596492353dfdc1033499b1a1776a5b928c22befff2a7daa30) | 

# Withdraw
### Timed Deal Provider
| Description   |     gas usage |% Difference| ~USD Price | Transaction |
|----------|:-------------:|------:|------:|---:|
| **Original Withdraw** |  `219,432` |-|0.66$|[link](https://testnet.bscscan.com/tx/0xbd6d75f5591f7ce9d0dec045707c4d46eb1d2a7323e9c4b98ec751c775945b2d) |
| **Immutable Withdraw** |  `510,122` |+132.5%|1.53$|[link](https://testnet.bscscan.com/tx/0xdbc2e438583ea94f5b5921bcdae28362b3d933a35b2e69c27556f7019e21d87c) | 

# Withdraw tests after gas optimization
### NFT poolIds

`Original` [10707](https://testnet.bscscan.com/token/0xe42876a77108e8b3b2af53907f5e533cba2ce7be?a=10707)
, `Old Immutable` [10708](https://testnet.bscscan.com/token/0xe42876a77108e8b3b2af53907f5e533cba2ce7be?a=10708)
, `Immutable` [10706](https://testnet.bscscan.com/token/0xe42876a77108e8b3b2af53907f5e533cba2ce7be?a=10706)


### Timed Deal Provider
| Description   |     gas usage |% Difference| ~USD Price | Transaction |
|----------|:-------------:|------:|------:|---:|
| **Original Withdraw** |  `219,432` |-|0.66$|[link](https://testnet.bscscan.com/tx/0x99ed027dc2d6d4496adecc6ea29e822be77115f24d42ab5d65803067a3fc2759) |
| **Old Immutable Withdraw** |  `510,122` |+132.5%|1.53$|[link](https://testnet.bscscan.com/tx/0x293d97560dc7be78e72fecb2c77b11a4065044412402d631ec8e65bf23244667) | 
| **Immutable Withdraw** |  `484,343` |+120.7%|1.45$|[link](https://testnet.bscscan.com/tx/0x03fc2519fd5cdc24efffa56a733b1a02e7cf1db9412887eae0a5cff036557932) | 

