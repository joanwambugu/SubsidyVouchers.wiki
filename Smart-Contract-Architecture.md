# 🧱 Smart Contract Architecture

This page explains the internal structure of the `SubsidyVouchers` smart contract, including:

- Key roles  
- Storage structures  
- Functional logic  
- Security considerations  

---

# 📌 Contract Overview

The contract manages agricultural subsidy vouchers issued by a government funder to farmers and redeemed by authorized suppliers.

The core responsibilities:

### ✔ Manage suppliers  
### ✔ Issue vouchers  
### ✔ Redeem vouchers  
### ✔ Maintain on-chain voucher state  

---

# 👥 Contract Roles

| Role | Description |
|------|-------------|
| **Funder** | The deployer; manages suppliers and issues vouchers |
| **Supplier** | Authorized by funder; redeems vouchers |
| **Farmer** | Voucher recipient |

---

# 🗃 Storage Structures

## **1. Supplier Mapping**

```solidity
mapping(address => bool) public isSupplier;
