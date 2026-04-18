# Integration Map

How components connect and what data flows between them.

### Erc721-stylus --> Frontend-scaffold

- **Source**: Erc721-stylus (`4f8162bd`)
  - Output ports: NFT Contract (contract)
- **Target**: Frontend-scaffold (`30e6a64f`)
  - Input ports: Contract ABI (contract), Network Config (config)

### Frontend-scaffold --> Wallet-auth

- **Source**: Frontend-scaffold (`30e6a64f`)
  - Output ports: App Context (config)
- **Target**: Wallet-auth (`279000a1`)
  
