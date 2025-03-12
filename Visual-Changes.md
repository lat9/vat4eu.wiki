This section identifies the visual changes made to your store (both admin and storefront) once the _VAT4EU_ plugin is installed and configured.

## Admin Changes
### `Customers :: Customers`
![customers_listing](https://github.com/user-attachments/assets/81e149ba-af63-4e6a-9e3b-653608f513ba)

_VAT4EU _integrates with your admin's `Customers :: Customers` listing display, identifying which customers have supplied a VAT Number and the validation-status of each. Clicking on the **Asc **or **Desc **links for the "VAT Number" column sorts the display based on the status of the associated VAT Number.

When sorted in **Asc **order, the customer records are displayed in the following status-order:

1. Validated via Admin Override, shows ![image](https://github.com/user-attachments/assets/71d795b7-2239-428d-99e6-929824eeb4a4)
2. Validated via VIES, shows ![image](https://github.com/user-attachments/assets/fe380120-781e-4cf6-b31f-a12b4b932b51)

3. Not Validated, shows 
![image](https://github.com/user-attachments/assets/d7f7164a-9c56-4ea1-ac2f-61125fb10e46)

4. Deemed Invalid by VIES, shows 
![image](https://github.com/user-attachments/assets/acc64021-600a-41e8-929a-a33b8e368763)

![customers_details](https://github.com/user-attachments/assets/8f6eda52-319c-4d31-b191-96b49a878f07)

When you click on the "Edit" button associated with a customer, the information-gathering page now includes fields where you can enter (or correct) a customer's VAT Number entry. If that VAT Number can't be automatically verified by the VIES service, there's a VAT Validation Override checkbox; ticking that box will allow the customer to create an order that qualifies for a VAT refund.

### `Customers :: Orders`

![orders](https://github.com/user-attachments/assets/7f3e9e3a-c46d-4d7e-9fae-5bec94049f13)

VAT4EU also updates your admin's `Customers :: Orders` display (as well as the display for any _Invoice _or _Packing-slip_) to include the VAT Number associated with the billing address for the order.

#### Order-Totals' Block
When a customer places an order with a validated VAT Number, VAT4EU's order-total modules update the order's "order-total" block to identify that the VAT has been removed from the order and includes a "reverse charge" disclaimer. This change is visible both in the storefront and the admin post-order displays.

![order_total_block](https://github.com/user-attachments/assets/17877939-5ae3-4639-8a1d-95f6894ad872)

## Storefront Changes

### Address Entry
![vat_number_entry](https://github.com/user-attachments/assets/2a09cd19-5c87-4789-91e5-e8013d25ec0c)

When VAT4EU is installed, the address-entry form on the following pages is modified, inserting the VAT Number field following the Company Name field as shown in the sample image.

1. address_book_process
2. checkout_payment_address
3. create_account
4. login

The information-icon, when clicked, displays a modal popup that illustrates the varied VAT formats for the EU countries. That information is a re-formatted version of the information on the [VIES](https://ec.europa.eu/taxation_customs/vies/faq.html#item_11) website, and is current as of 2024-10-01. The content is provided by catalog/includes/languages/english/html_includes/define_vat4eu_formats.php.

_**Note**_: The VAT Number input will be added only if you have set `Configuration :: Customer Details :: Company` to true!

### Address Display
![address_block](https://github.com/user-attachments/assets/88c6749a-609c-48b7-9688-ce157bc5b6ab)

Each customer address-block in the storefront display is also modified, adding any VAT Number associated with a customer's **billing **address. The sample image shows this rendering for the `checkout_confirmation page`. The following Zen Cart pages are included in this processing:

1. address_book
2. account_history_info
3. checkout_confirmation
4. checkout_one (Part of the One-Page Checkout plugin)
5. checkout_one_confirmation (Part of the One-Page Checkout plugin)
6. checkout_payment
7. checkout_payment_address
8. create_account_success

