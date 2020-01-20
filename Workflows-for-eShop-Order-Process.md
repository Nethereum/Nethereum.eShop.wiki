## Workflows for eShop Order Process

The following diagrams use these lane names:

| Lane | Description |
|--|--|
| eShop UI | User facing frontend to raise Purchase Orders. |
| eShop Backend | App that listens for Smart Contract Purchase Order events and raises Sales Orders to fulfill them. |
| eShop Admin UI | Used by eShop admins to mark orders as goods issued, to retrieve funds, handle disputes. |
| Contracts | Smart contracts to raise Purchase Orders, handle escrow release, disputes. |

### Basket Process
Covers UX when creating a shopping basket, checkout, entering postal address and the Ethereum transaction process.

_not started_

### PO Create
The PO creation process starts with a transaction being posted to Ethereum, ends with PO being approved.

[[image here when path known]]

### PO Process
PO processing starts with an approved PO and covers goods issue, goods receipt, funds release and PO being closed.

[[image here when path known]]