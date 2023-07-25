The following is an overview of public endpoints associated with different providers, elucidating how tokens can be minted, deposited, withdrawn, or refunded in this system.

---
# Public Endpoints for Providers

## LockDealNFT:
- **Base NFT (IERC721)**: Interface for the NFT.
- **Data View Function**: Retrieves data.
- **Split**: Linked to NFT Mint function.

## Provider:
- **Create**: Linked to NFT Mint and token Deposit functions.

### Withdraw:
- **Transfer**: User transfers NFT to LockDealNFT for token withdrawal.

### Refund:
- **Transfer**: For refunds, user transfers NFT to Refund Provider.
---