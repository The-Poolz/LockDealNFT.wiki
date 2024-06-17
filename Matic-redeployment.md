`6/17/2024`
### 1. Disable contracts:
Due to the vulnerabilities, the `RefundProvider`, `CollateralProvider`, `SimpleBuilder`, and `SimpleRefundBuilder` contracts have been updated to newer versions.

Comparing changes: https://github.com/The-Poolz/LockDealNFT/compare/v0.9.1-ironblocks...v0.9.6

**RefundProvider**
```
0xb6B0d332F3B4de249a0108bb58F0A60bb059d0Ee
```
`SetApprovedContract` to **false**: https://polygonscan.com/tx/0xd6908a5f4a559aa175cb90460362d6577cf81b54352f13c5147809a0b4c34286

**SimpleRefundBuilder**
```
0xaAA06C1b7D9Bd4577925a7535165e2F76E0f6969
```
`SetApprovedContract` to **false**: https://polygonscan.com/tx/0x1dc534def625e8cdc3ba2d2760badd7c4a882cfe6057e85b412021e0b7036277


**CollateralProvider**
```
 0xd9f092eD4536E658A039019A7022C2Cff8BCB549
```
`SetApprovedContract` to **false**: https://polygonscan.com/tx/0x6e53532e07b8efee4da90c499e51df4412be9ab1786180b4a550304b34191dea


**SimpleBuilder**
```
0x19DC2A2F214cC7538AF8f138637b21D150eE1030
```
`SetApprovedContract` to **false**: https://polygonscan.com/tx/0x6b196287dcbbc8cb2ba9170e3e91b7f78d3e36805c2387b80362b5df7a9d45de

### 2. Update contracts versions
**RefundProvider**
```
0x34fbf73bfe879b868ae2c0f205762798e29b7037
```
**SimpleRefundBuilder**
```
0xa20262e67e46b40bdf6e647b3eac3acb504ad04d
```
**CollateralProvider**
```
 0x969d6a2a995e0a6e2f82803840581e21ee6f3a97
```
**SimpleBuilder**
```
0x8d82b419a15deb20c43934f5a40ecf876df37e93
```