This section presents each provider and describes the metadata attributes associated with each one.

we can use this information in this format: https://docs.opensea.io/docs/metadata-standards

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
- Attributes for CollateralId Pool
- Attributes for next Pool (poolId +1)
- MainCoin

### CollateralProvider:
- Left Amount for Main Coin Collector (poolId + 1)
- Left Amount for Token Holder (poolId + 2)
- Left Amount for Main Coin Holder (poolId + 3)
- finishTime

### BundleProvider:
- LastSubPoolId
- Attributes for next Pool (poolId + 1)
- Attributes for each subsequent pool up to the LastSubPoolId