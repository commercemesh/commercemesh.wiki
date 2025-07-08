<!-- discovery-node.md — GitHub article for the CMP Wiki -->

# Discovery Node
> **Machine-readable product search for AI-native commerce**  
> *“Stop building storefronts; start publishing feeds.”*

---

## 1 ▪ What Is a Discovery Node?

A **Discovery Node** ingests machine-readable product feeds published by brands and exposes a standardized search API that AI purchasing agents can query in real time.  
Think of it as *Google Search— but for live inventory, commercial terms, and agent consumption*.

- **Spec:** [`spec/discovery/v0.1`](https://github.com/commercemesh/commercemesh/blob/main/spec/discovery/v0.1/README.md)  
- **Status:** Draft v0.1 – open for feedback  
- **Namespace URI:** `cmp:discover`

---

## 2 ▪ Why It Exists

| Traditional Commerce | Discovery Node Approach |
|----------------------|-------------------------|
| Human scrolls storefronts by SKU or category | AI agent sends one semantic query to hundreds of nodes |
| Static product pages & manual price lists | Live JSON feeds with stock, price, and offer terms |
| Pay-to-play search ranking | Open protocol—no ad tax or ranking black-box |
| Checkout failures on out-of-stock items | Real-time availability prevents dead-cart scenarios |

---

## 3 ▪ Core Capabilities

| Capability | What It Enables |
|------------|-----------------|
| **Multi-Supplier Search** | Agents query across hundreds of discovery nodes simultaneously. |
| **Offer-Level Comparison** | Compare complete commercial terms: price, MOQ, warranty, payment terms. |
| **Intent-Based Discovery** | Semantic search understands natural language (“fast delivery dental supplies for pediatric practice”). |
| **Real-Time Inventory** | Live availability across suppliers prevents failed purchase attempts. |

---

## 4 ▪ High-Level Architecture

```mermaid
flowchart LR
  subgraph "Brand Side"
    A["Product Feed (JSON-LD)"]
  end

  subgraph "Agent Side"
    C["AI Purchasing Agent"]
  end

```

### 5 ▪ Contributing
Read the [spec](https://github.com/commercemesh/commercemesh/tree/main/spec/discovery/v0.1) → open an Issue if you spot gaps.
Implement a custom discovery node, open a PR to add your node to the discovery registry

### 6 ▪ Next Steps
⭐ Star the repo if you find the spec useful.

🗣 Join our Discord → #discovery-node for architecture chat.

📝 Add your node to registry/discovery-nodes.json.

Let’s make discovery autonomous, open, and programmable.