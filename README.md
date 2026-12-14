# GST Invoice Calculation Notes (India)

Practical notes for developers building e-commerce, billing or ERP features for Indian businesses. Always confirm current rules with a CA; these notes cover the logic, not legal advice.

## Intra-state vs inter-state

- Seller and place of supply in the same state: **CGST + SGST**, each half of the rate
- Different states: **IGST** at the full rate
- Place of supply for goods is usually the delivery address; store state code on every address

## Line-level calculation

Calculate tax per line item, not on the invoice total:

```php
$taxable = round($qty * $unitPrice - $discount, 2);
$tax     = round($taxable * $rate / 100, 2);
if ($intraState) {
    $cgst = round($tax / 2, 2);
    $sgst = $tax - $cgst; // avoids losing a paisa to rounding
} else {
    $igst = $tax;
}
```

## Tax-inclusive prices

Most consumer prices in India are shown inclusive of GST. Back-calculate:

```php
$taxable = round($inclusivePrice * 100 / (100 + $rate), 2);
$tax = $inclusivePrice - $taxable;
```

## Invoice must-haves

- Seller GSTIN, invoice number (unique per financial year), date
- Buyer GSTIN for B2B invoices
- HSN/SAC code per line
- Taxable value, rate and tax amount per line
- Place of supply

## Other cases to plan for

- Credit notes for returns, linked to the original invoice
- Shipping charges taxed at the rate of the main supply where applicable
- E-invoicing and e-way bills above the notified thresholds
- Round-off line for the final payable amount

---

Written by Arun Tyagi, Laravel developer in Noida, India. I build e-commerce and billing platforms for Indian businesses: [custom e-commerce platform development](https://aruntyagi.com/solutions/ecommerce-platform). Website: [aruntyagi.com](https://aruntyagi.com/)
