# Merkle Airdrop Extravaganza

Learn how to implement **Merkle-style airdrops** with digital signatures using Foundry. This project is part of the Cyfrin Advanced Foundry Curriculum and teaches you how to build a secure, audit-friendly airdrop system. :contentReference[oaicite:0]{index=0}

---

##  Features

- **Generate Merkle proofs** for a whitelist of recipients.  
- **Deploy a Merkle Airdrop contract** that verifies claims via proofs.  
- **Support multiple environments**:
  - Local deployment via Anvil
  - zkSync—theory-to-practice for L2 deployment  
- **Signature-based claim validation** for added security.  
- **Claim replay protection** and “already claimed” checks.  
- **Full testing & gas analysis** using Forge.  
- Support for **zkSync Sepolia and local zkSync Node** interactions. :contentReference[oaicite:1]{index=1}

---

##  Tech Stack

- **Solidity** — Smart contract language  
- **Foundry** — Forge, Cast, and Anvil for development, testing, and deployment  
- **zkSync Foundry Extension (optional)** — zkSync-compatible deployments  
- **Makefile scripts** — Automate proof generation, deployment, claim, and testing flows

---

##  Quick Developer Setup

Run these commands from the project root:

```bash
# Build & install dependencies
make

# Or
forge install && forge build

# Generate Merkle proofs
make merkle

# Start a local Anvil node
make anvil

# Deploy to local Anvil network
make deploy

# Sign and claim an airdrop via scripts
make sign
make claim

# Optional: deploy to zkSync local node
make zk-anvil
make deploy-zk

# Run tests & estimate gas usage
forge test
forge snapshot

# Format code
forge fmt
