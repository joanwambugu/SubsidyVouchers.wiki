# 🌾 Subsidy Voucher DApp — Overview

Welcome to the official wiki for the **Subsidy Voucher DApp**.  
This wiki provides full documentation for deploying, using, and extending the system.

---

## 🎯 Project Purpose

This DApp solves the challenge of **fraud and inefficiency in agricultural subsidy distribution** by using blockchain technology to provide:

- 🔐 Transparency  
- ➕ Traceability  
- 🧾 Immutable voucher records  
- ✔ Role-based access control  
- 🌐 Supplier validation  
- 🛡 Fraud prevention (no double-redemption)

---

## 👥 Roles in the System

### 👤 **Funder**
- Deploys the smart contract  
- Registers suppliers  
- Issues vouchers to farmers  

### 🏪 **Supplier**
- Must be registered by the funder  
- Redeems vouchers on behalf of farmers  

### 👨‍🌾 **Farmer**
- Receives vouchers (recorded on-chain)

---

## 🧱 System Architecture

+-----------------------+
| Funder Wallet |
| (MetaMask / Web3) |
+----------+------------+
|
v
+-----------------------+
| SubsidyVouchers.sol |
| Smart Contract |
+----------+------------+
|
v
+-----------------------+
| Supplier Wallets |
| (MetaMask Accounts) |
+-----------------------+
