# Architecture

## Dependency Graph

```mermaid
graph TD
  4f8162bd["Erc721-stylus (erc721-stylus)"]
  30e6a64f["Frontend-scaffold (frontend-scaffold)"]
  279000a1["Wallet-auth (wallet-auth)"]
  4f8162bd --> 30e6a64f
  30e6a64f --> 279000a1
```

## Execution / Implementation Order

1. **Erc721-stylus** (`4f8162bd`)
2. **Frontend-scaffold** (`30e6a64f`)
3. **Wallet-auth** (`279000a1`)
