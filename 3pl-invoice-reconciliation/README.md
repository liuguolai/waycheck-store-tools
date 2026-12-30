# 3PL invoice reconciliation in Excel

**Did your warehouse reverse the second pick fee?** Check up to five shipments against a first-item and extra-item rate card. You can start with one line from an invoice, without preparing a CSV or sending anyone your records.

**[Download the free Excel workbook](https://github.com/liuguolai/waycheck-store-tools/raw/refs/heads/main/3pl-invoice-reconciliation/3pl-pick-fee-check.xlsx)** · [Check two CSV files in your browser](https://waycheck-3pl.xiayi-3251.chatgpt.site/#check)

![Five fictional shipments. C has two $2.50 fees and D has the same fees plus a $2.50 credit.](pick-fee-example.png)

## Check one charge before you close the month

1. Save a local copy. Replace both rates with the USD amounts in your contract. Use one warehouse, one billing period and one rate tier.
2. Replace row A with the billable units and first pick fee for one shipment. Add a second pick fee only if the invoice lists one. Enter credits as positive amounts, or zero if none. Keep names and order numbers out of the sheet.
3. Read that row's difference. Clear the other sample inputs before using your own figures. The totals cover all five rows, so only use them after replacing all five examples.

In the fictional example, shipments **C and D** each have two $2.50 charges for one item. C is $2.50 above the expected rate. D has a $2.50 credit, so its net charge matches the rate. Check the reversal reference before raising a dispute. If a credit arrived on a later statement, keep its posting date and count it once.

For C, ask the warehouse which parcel each charge belongs to. Two separately billable shipments can explain a repeated amount. A difference alone does not establish a refund.

## When you have more than two fee lines

Use the browser checker with the original exports. One billable shipment should have one ID, even if the customer order was split. Use the same anonymized ID in both files.

| File | Columns | What to include |
| --- | --- | --- |
| Shipments | `order_id,units` | One row per shipment and its billable unit count |
| Charges | `order_id,fee_type,amount` | All pick charges and related credits, each on its own row. Use `pick` and `credit` |

Choose both UTF-8 CSVs, confirm the columns, enter the rates and select **Run audit**. The workbook itself is for manual checks. Neither method covers storage, freight, tax, volume tiers or monthly minimums.

We make WayCheck 3PL. The workbook is free. The browser checker processes files locally and checks up to 250 data rows per file for free. Larger supported files get a partial preview of up to 25 matched IDs. The optional single-user offline Pro v1 costs $39 once.

For feedback, describe the problem with fictional amounts in a public issue. Never post invoices, order IDs, buyer details or license keys.
