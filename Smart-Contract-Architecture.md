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

Determines whether an address is a registered supplier.

2. Supplier Array
address[] public supplierList;


Stores all suppliers for frontend listing.
The UI uses this to populate the supplier dropdown.

3. Voucher Storage
mapping(uint256 => Voucher) public vouchers;


Each voucher stores:

struct Voucher {
    uint256 id;
    address farmer;
    uint256 amount;
    uint256 issueTime;
    address supplier;
    uint256 redemptionTime;
    Status status;
}

🔄 Voucher Lifecycle
Issued  --->  Redeemed  --->  Expired


Status enum:

enum Status { Issued, Redeemed, Expired }

🔐 Access Control
Only the Funder can:

Register suppliers

Issue vouchers

Enforced with:

modifier onlyFunder {
    require(msg.sender == funder);
    _;
}

Only registered suppliers can redeem vouchers
require(isSupplier[msg.sender], "SV: Only a registered supplier can redeem");

🛡 Security Features

Prevents double redemption

Requires valid voucher ID

Validates supplier is registered

Ensures farmer address is non-zero

No external dependencies

Simple immutable contract (low attack surface)

📝 Events
Voucher Issued
event VoucherIssued(uint256 voucherId, address farmer, uint256 amount, uint256 issueTime);

Voucher Redeemed
event VoucherRedeemed(uint256 voucherId, address supplier, address farmer, uint256 amount, uint256 redemptionTime);


These allow:

Off-chain logging

Auditing

Frontend event tracking

This architecture ensures transparency, prevents fraud, and maintains a clean workflow for funder/supplier interactions.
