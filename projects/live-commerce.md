# Live Commerce · Mobile Orders and Staff Operations

**Connecting product selection, session selling and inventory management.**

[Back to portfolio](../README.md)

![Staff editor with synthetic product and inventory](../assets/live-product-editor.png)

*Product setup screenshot using synthetic product details.*

## The business problem

Livestream sales involve more than a checkout form. Staff prepare products, release them during a session, manage sizes and colours, handle later additions and reconcile each customer's order. The same physical product can also appear in more than one session.

## What I built

- A mobile storefront for selecting a selling session, product specifications and quantities.
- A staff workspace for session preparation, product listing, sales slips and manual order adjustments.
- Reusable product templates with images and flexible variant fields.
- Inventory handling by product variant, including shared physical stock across sessions while retaining session-specific prices and sales records.
- Printable sales documents and Excel exports for operational follow-up.
- Recovery paths for interrupted saves and expired staff sessions, with existing drafts retained where supported.

## Mobile selection

<img src="../assets/live-product-picker.png" alt="Mobile product selection with colour, size, fit and quantity controls" width="320">

The variant picker brings colour, size, fit and quantity into one mobile dialog. Customers can check the complete selection before adding it to their cart.

## A design decision that matters

**Physical stock and session sales are different records.** A reusable product identity owns shared availability; a session retains its own selling context. Stock changes use transactional operations so an order adjustment can update the relevant inventory alongside the sales record.

**Original orders and staff adjustments remain traceable.** Order handling includes explicit cancellation and stock-return decisions rather than treating every edit as a replacement of the original purchase.

## Technology

JavaScript modules · Node.js · MySQL/MariaDB · SQLite for local workflows · responsive HTML/CSS · spreadsheet generation · browser and business-rule QA scripts

## Demonstrated scope

The screenshots show product preparation and customer selection with synthetic products. Payments and customer follow-up are handled through the business's contact channels. Social-platform comment capture is outside this showcase.

**中文摘要：** 为直播卖货设计的手机选款与工作人员运营系统，覆盖场次、商品规格、共享库存、销售单、手工改单、打印及 Excel 导出。重点是把顾客选款和后台操作接成完整业务流程。

[Image credits](../ASSET-CREDITS.md) · [Back to portfolio](../README.md)
