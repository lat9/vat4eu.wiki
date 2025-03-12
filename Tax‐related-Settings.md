If you haven't already set up the taxes for your store, now is the time!.

_**Note**_: I am neither an accountant nor a tax attorney; the configuration suggested here is, I believe, the minimum required for the EU [MOSS Scheme](https://europa.eu/youreurope/business/vat-customs/moss-scheme/index_en.htm). Please consult your tax authority for verification!

## Configure Your Store

First, you'll need to configure your store's base settings using your admin's `Configuration :: My Store`:

1. **Country**. Choose your EU-based country from the drop-down list.
2. **Basis of Product Tax**. Set this value to `Shipping`.
3. **Basis of Shipping Tax**. Set this value to `Shipping`.
4. **Display Prices with Tax**. Set this value to `true`.
5. **Display Prices with Tax in Admin**. Set this value to `true`.

## Define Tax Zones

Next, you'll define the taxable "zones" to be used for your store, using your admin's `Locations / Taxes :: Zone Definitions` tool. This section identifies the minimum requirements for this setup, assuming that you will be charging the same VAT rate for all taxable products shipped within the European Union, including your store's country.

1. Click the "Insert" button and …
   1. Set the Zone Name to European Union.
   2. Set the Description to EU Countries.
   3. Click the "Insert" button to save that definition.
2. Click the "Details" button associated with the European Union zone and for each country currently in the EU…
   1. Click the "Insert" button.
   2. Choose the country name from the Country drop-down.
   3. Leave the Zone selection as All Zones.
   4. Click the "Insert" button to save that zone definition.<br>
When you have added all the EU countries to the list, click the "Back" button.
3. Click a "Tax Rates" button, then the "New Tax Rate" button and …
   1. Choose the Tax Class Title, e.g. Taxable Goods, from the drop-down.
   2. Choose European Union from the Zone drop-down.
   3. Identify the associated Tax Rate (%) value; for a 25% tax, you'll enter 25.
   4. Enter the Description of the tax. Remember that this value is displayed to the customer, so enter something like EU VAT (25%), inc (assuming that you're using a 25% rate).
   5. Click the "Insert" button to save that tax-rate definition.