
Front end bit
* As user I want Search Product catalogue so I can find a product to add to basket
  - Search by product name (ie book title)
  - Search by product brand (ie book author)
  - Sort by product rank (top sold)
- name, author, price (dai) 
* As a user I want to see Top / Recommend products to help me decide what to buy
* As a user I want to see the details of a product
(Schema etc info)
* As user I want to see the total items in my basket, so that I can validate that I have purchases to complete
* As user I want to Add Product to basket
* As user I want to see the Products in my basket 
* As user I want to see the total price of my basket 
* As a user I want to login to the system using my Ethereum account so that I can access my areas without using email and password
  - If a external user has logged in for the first time will be prompted to enter more details if wanted to create a record in the system
* As a user I want to complete an order using the items on my basket
- Step 1 : The system will validate if user is authenticated (if not login.. process with redirect)
- Step 2 : The sytem will confirm delivery address (and allow user to add address to their profile)
- Step 3.1: Validation (Wonka) delivery rights, validate stock
- Step 3.2: The system will calculate delivery cost (method) and taxes (Wonka) 
- Step 5: The system will display user overall information
- Step 6: User will confirm and submit order / quote to blockchain. (with quotation id, wonka rule id and eshop signature of request)
An order is signed and confirmed by the eShop submitted to the smart contract (and smart contract validates and attaches the address to order) How long is a quotation valid?

Notes: The order will not include user delivery postal address
- Step submission: 
     + Order gets created by the eshop and signed internally for verification
     + Order is submitted to Nethereum.Ui (Metamask) and await for transaction hash
     + If failed basket remain the same
     + On transaction hash response (we dont not yet if mined) the hash is added to the basket (status not confirmed in chain)
     + Backoffice can start checking for hashes to validate if in chain and start fulfilment process using the quote number / nonce

* As a user I want to resubmit my order on order submission failed (txn receipt of the txn hash)
   
* As a user I want to order future released items (proof of order, token who bought it first!)

Manual backoffice for demonstration

* As an administrator I want to see new orders
* As an administrator I want to mark as accepted the order Accepted, Ready for Shipment, In Transit, Delivered
* As a delivery person I want to be able to sign delivery of an order / item

* As a user I want to cancel an order
* As a user I want to have a token to validate proof of purchase / ownership of a product
* As a user I want to return an item
* As a delivery person I want to be able to sign collection of an order / item (that could be at warehouse or a returned item)

Statuses order from Kevin
```
    enum PoItemStatus
    {
        Initial,                // 0  expect never to see this
        Created,                // 1  PO item has been created in the contract
        Accepted,               // 2  PO item has been accepted by the seller and a corresponding SO item created
        Rejected,               // 3  PO item has been rejected by the seller
        ReadyForGoodsIssue,     // 4  PO item is ready for goods issue
        GoodsIssued,            // 5  PO item has been posted or issued by the seller
        GoodsReceived,          // 6  PO item has been received by the buyer or escrow time exceeded
        Completed,              // 7  PO item is complete and escrow funds released to the buyer wallet
        Cancelled               // 8  PO item has been successfully cancelled and funds refunded to buyer wallet
    }
```
 
Phase 2 (Tokens!)

2 Any user can go to the ethereum smart contract and enter items that wants to buy (these won't include any pricing and not attached to a quotation necessarily), then the eShop backend processing can automate the quotation to price the books.
The user will need to provide information of delivery postal address to 

Remember API!!! Ethereum 