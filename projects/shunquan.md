# SHUNQUAN · Multi-brand Automotive Platform

**Helping international buyers move from model research to available vehicles.**

[Open website](https://shunquancars.com/en/) · [Back to portfolio](../README.md)

![SHUNQUAN public homepage](../assets/shunquan-home.png)

## The business problem

A model catalogue and a stock list answer different questions. Buyers may want to understand a brand or model before a particular vehicle is available. Staff need to maintain those reusable descriptions without confusing them with the price, condition and availability of individual cars.

## What I built

- A responsive public website with brand browsing, model information, available inventory and enquiry entry points.
- A structured catalogue connecting manufacturers, models, model years and optional variants to individual stock.
- An admin workflow for editing vehicle details, processing images, previewing content and explicitly publishing a version.
- Six-language presentation: English, Simplified Chinese, Arabic, Spanish, French and Russian.
- AI translation controls that generate candidates for selected fields and let staff review and apply the results.

## A design decision that matters

**Model content and stock are separate.** A model page can remain useful while specific vehicles come and go. Manufacturers are part of the controlled catalogue, rather than being inferred from a dealer name or an ambiguous short model name.

**Editing and publishing are separate actions.** Public inventory reads published snapshots, allowing staff to work on drafts without changing the customer-facing version immediately.

## Translation review

![Translation review interface with synthetic Arabic vehicle copy](../assets/shunquan-translation-review.png)

*Local QA screenshot with synthetic vehicle content.*

Translation candidates stay in the editor for review. The field-level workflow checks the current source and target content before applying a result, helping avoid overwriting text that has changed while a request is running.

## Technology

TypeScript · React · Next.js App Router · Node.js · MySQL/MariaDB · Drizzle · S3-compatible object storage · Sharp · Vitest · Playwright

## What to explore

Open the homepage, browse a brand, inspect a model and follow through to available inventory. This shows how the information architecture supports both early research and a concrete purchase enquiry.

**中文摘要：** 面向海外买家的多品牌汽车平台。把品牌、车型和年款资料与具体实车库存分开管理，提供六语言前台、管理后台、图片处理、发布预览及 AI 翻译审核。

[Image credits](../ASSET-CREDITS.md) · [Back to portfolio](../README.md)
