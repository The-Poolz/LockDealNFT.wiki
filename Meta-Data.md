This section presents each provider and describes the metadata attributes associated with each one.

## LockDealNFT: 
- Token
- Provider
- {Back-end}.last-block

## Simple Providers:

### DealProvider:
- leftAmount

### LockProvider:
- DealProvider.leftAmount
- startTime

### TimedProvider:
- DealProvider.leftAmount
- LockProvider.startTime
- finishTime
- startAmount

## Advanced Providers:

### RefundProvider:
- RateToWei
- CollateralId
- Provider for next Pool (poolId +1)
- Attributes for next Pool (poolId +1)
- MainCoin

### CollateralProvider:
- Left Amount for next Pool (poolId + 1)
- Left Amount for Pool after next (poolId + 2)
- Left Amount for Pool three steps ahead (poolId + 3)
- finishTime

### BundleProvider:
- LastSubPoolId
- Attributes for next Pool (poolId + 1)
- Attributes for each subsequent pool up to the LastSubPoolId