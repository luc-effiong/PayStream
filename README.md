# PayStream – Trustless Bitcoin Payment Request Protocol

## Overview

**PayStream** is a decentralized, trustless payment orchestration protocol designed for the Stacks ecosystem. It enables programmable, **time-bound sBTC payment requests** that can be fulfilled by any network participant. Each payment request is tracked on-chain with comprehensive metadata, automatic expiration, and auditability, all while leveraging **Bitcoin’s finality** and **Stacks’ smart contracts**.

Built for **merchants, freelancers, and DeFi protocols**, PayStream provides a robust infrastructure for Bitcoin-native payment flows.

---

## Key Features

* **Trustless Payment Requests** – Anyone can create a payment link specifying recipient, amount, and expiration.
* **Time-Locked Requests** – Payment links automatically expire after the defined block height.
* **Permissionless Fulfillment** – Any participant can fulfill a request on behalf of the payer.
* **Full Lifecycle Management** – States include *pending*, *paid*, *expired*, and *canceled*.
* **Auditability** – Every action is recorded and queryable on-chain.
* **Comprehensive Indexing** – Query links by creator, recipient, or fulfiller.
* **Protocol Statistics** – Track total volume, fulfilled requests, and outstanding links.
* **Batch Operations** – Efficient querying for UI and off-chain services.

---

## System Overview

PayStream consists of a single **Clarity smart contract** deployed on Stacks. It orchestrates **payment links**—structured requests for sBTC transfers that are bound by time and state.

### Lifecycle of a Payment Link

1. **Creation**

   * A creator defines the recipient, amount, expiration (in blocks), and optional memo.
   * The contract stores the link in `payment-links` and indexes it by creator and recipient.

2. **Fulfillment**

   * Any participant can fulfill the request by transferring sBTC to the recipient.
   * The contract updates the state to `paid` and records the fulfiller.

3. **Expiration**

   * If the expiration block passes without fulfillment, the link may be marked `expired`.
   * Expiration can be executed by anyone for cleanup.

4. **Cancellation**

   * The creator can cancel any still-pending request.

---

## Contract Architecture

### State Constants

* **Lifecycle States:** `pending`, `paid`, `expired`, `canceled`.
* **Error Codes:** Comprehensive error handling for invalid IDs, expired links, insufficient funds, unauthorized access, etc.

### Core Data Structures

* **payment-links (map):**
  Stores all payment link metadata: creator, recipient, amount, expiration, state, memo, and fulfillment details.
* **links-by-creator / links-by-recipient / links-by-fulfiller:**
  Secondary indexes for efficient querying.
* **Protocol Statistics:**
  Tracks total links created, fulfilled, and total volume processed.

### Public Entry Points

* `create-payment-link` – Create a new request.
* `fulfill-payment-link` – Fulfill a request with sBTC transfer.
* `cancel-payment-link` – Cancel a pending request.
* `mark-expired` – Mark expired requests.
* `get-multiple-links` / `get-links-batch` – Batch retrieval for UI optimization.

### Read-Only Queries

* `get-payment-link` – Retrieve full metadata of a link.
* `get-creator-links` / `get-recipient-links` / `get-fulfiller-links`.
* `get-link-status` – Extended view with state, expiration, and blocks remaining.
* `get-protocol-stats` – Global analytics.

---

## Data Flow

### Payment Creation

```mermaid
flowchart LR
    A[Creator] -->|create-payment-link| B[(PayStream Contract)]
    B -->|Store| C[Payment Link Record]
    B --> D[Indexes: Creator & Recipient]
    B --> E[Emit Event: link-created]
```

### Fulfillment

```mermaid
flowchart LR
    F[Fulfiller] -->|fulfill-payment-link| B[(PayStream Contract)]
    B -->|Transfer sBTC| G[Recipient]
    B --> H[Update State to Paid]
    B --> I[Add to Fulfiller Index]
    B --> J[Emit Event: link-fulfilled]
```

### Expiration / Cancellation

```mermaid
flowchart LR
    X[Anyone or Creator] -->|mark-expired / cancel-payment-link| B[(PayStream Contract)]
    B --> Y[Update State: Expired/Canceled]
    B --> Z[Emit Event]
```

---

## Usage

### Example – Creating a Payment Request

```clarity
(contract-call? .paystream create-payment-link 
    'ST3ABC...XYZ   ;; recipient  
    u1000000        ;; amount in sats (1,000,000 sats = 0.01 BTC)  
    u1440           ;; expiration in blocks (~10 days)  
    (some "Invoice #42") ;; optional memo  
)
```

### Example – Fulfilling a Payment Request

```clarity
(contract-call? .paystream fulfill-payment-link u1)
```

---

## Governance & Upgradability

* The contract is initialized with an **owner** for governance and potential protocol upgrades.
* Future upgrades may include:

  * Attaching Bitcoin tx-hash references to fulfillment records.
  * Configurable fee models for merchants or protocol revenue.
  * Integration with DeFi protocols for automated payment routing.

---

## Conclusion

**PayStream** brings **programmable Bitcoin-native payments** to the Stacks ecosystem, enabling robust invoicing, subscription models, and trustless settlement rails for both individuals and protocols.
