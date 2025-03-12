VAT4EU provides two (2) order-total modules that activate when an order qualifies for a VAT Refund; use your admin's `Modules :: Order Total` tool to "Install" each of these modules:
1. **ot_vat_refund**. This order-total negates any tax associated with the order. Its Sort Order must be after that associated with your store's `ot_tax` for proper operation.
2. **ot_vat_reverse_charges**. This order-total adds a disclaimer to the order, indicating that "VAT reverse charges" are in effect. Its _Sort Order_ must be after that associated with your store's `ot_total` for proper operation.

The image below illustrates a sample order-total block for an order that qualifies the purchaser for a VAT Refund, essentially backing-out any tax-related charges for the order and adding the "reverse charge" disclaimer.

![order_total_block](https://github.com/user-attachments/assets/d4d685c1-119b-4731-8516-4b7fd7e6c7d7)
