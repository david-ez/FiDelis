# FiDelis - Token-based Loyalty Program Smart Contract

FiDelis is a Clarity smart contract designed to power blockchain-based loyalty programs. It issues fungible loyalty tokens that can be transferred, redeemed for rewards, and managed by a program owner. The contract includes reward catalog management, secure token handling, and strict access control for administrative actions.

---

## Features

### Token System

* **Name & Symbol**: Defines loyalty tokens with customizable name (`LoyaltyToken`) and symbol (`LYT`).
* **Balance Tracking**: Uses `token_balances` map to store token balances per user.
* **Transferable**: Members can securely transfer tokens between accounts.
* **Minting**: Only the contract owner can mint new tokens to reward loyal users.

### Reward Catalog

* Rewards are stored in `reward_catalog`, indexed by unique reward IDs.
* Each reward has:

  * **Name** (e.g., "Discount Coupon")
  * **Cost** (tokens required to redeem)
  * **Available Quantity** (number of items left in stock)
* Catalog dynamically expands as the owner adds new rewards.

### Redemption

* Members can redeem rewards by burning tokens equal to the reward's cost.
* Reward stock decreases automatically upon redemption.
* If stock is exhausted, rewards cannot be redeemed.

---

## Functions

### Read-Only

* `get-name` → Returns the loyalty token name.
* `get-symbol` → Returns the token symbol.
* `get-balance (user_account)` → Returns token balance of a user.
* `get-reward (reward_id)` → Fetches details of a specific reward.

### Public

* `transfer (amount from_account to_account)`
  Transfer tokens between accounts with authorization and validation checks.

* `mint (amount to_account)`
  Owner-only function to mint new tokens into circulation.

* `add-reward (name cost quantity_available)`
  Owner-only function to add new rewards to the catalog.

* `redeem-reward (reward_id)`
  Users spend tokens to claim available rewards.

---

## Access Control

* **Owner-only functions**: `mint`, `add-reward`
* **User functions**: `transfer`, `redeem-reward`
* Ownership is set at contract deployment (`contract_owner = tx-sender`).

---

## Error Handling

The contract uses descriptive error constants for better traceability:

* `ERR-UNAUTHORIZED (u100)` – Caller lacks permission.
* `ERR-LOW-BALANCE (u101)` – Insufficient tokens.
* `ERR-INVALID-QUANTITY (u102)` – Quantity must be greater than zero.
* `ERR-REWARD-UNAVAILABLE (u103)` – Reward does not exist or is out of stock.
* `ERR-INVALID-RECIPIENT (u104)` – Invalid recipient for transfers.
* `ERR-INVALID-NAME (u105)` – Reward name cannot be empty.

---

## Summary

FiDelis is a robust loyalty program contract that enables businesses to reward users with blockchain-backed tokens. Its features include token minting, transfers, a reward redemption system, and strong administrative control for managing rewards. This ensures a fair, transparent, and efficient loyalty ecosystem.
