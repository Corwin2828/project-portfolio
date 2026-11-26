# Jadeway · Multilingual Vehicle Inventory

**Presenting export inventory clearly across languages and screen sizes.**

[Open website](https://jadewaycar.com/en/) · [Arabic version](https://jadewaycar.com/ar-sa/) · [Back to portfolio](../README.md)

![Jadeway public homepage](../assets/jadeway-home.png)

## The business problem

International buyers need to understand vehicle details, availability and commercial terms in their own language. Staff also need an editing workflow suited to the languages they work in.

## What I built

- A responsive customer-facing website in English, Simplified Chinese, Arabic, Spanish, French and Russian.
- Inventory browsing, vehicle details, enquiries and logistics-responsibility information.
- Arabic right-to-left presentation, including language-aware navigation and layouts.
- An admin interface supporting Russian and Simplified Chinese.
- A vehicle publishing workflow with image processing and public publication snapshots.

## Arabic on mobile

<img src="../assets/jadeway-arabic-mobile.png" alt="Jadeway Arabic mobile homepage with right-to-left navigation and content" width="320">

*Public Arabic homepage captured on 26 November 2026.*

## A design decision that matters

**Localization includes layout and operations.** Arabic changes reading direction, while staff language needs are handled in the admin interface. The product therefore considers both the customer's reading experience and the operator's working environment.

**Commercial quantities retain a shared meaning.** Prices use USD and mileage uses kilometres across language versions, so switching languages does not silently change the units or pricing basis.

## Technology

TypeScript · React · Next.js App Router · Node.js · MySQL · Drizzle · S3-compatible object storage · Sharp · Vitest · Playwright

## What to explore

Compare the English and Arabic homepages, then browse the inventory. Look at navigation, reading direction, vehicle presentation and how enquiries connect to the catalogue.

Jadeway shares an automotive application foundation with the other vehicle projects in this collection. Its case study emphasizes localization and the international buyer experience.

**中文摘要：** 面向国际买家的六语言汽车库存网站，重点展示响应式前台、阿拉伯语从右向左布局，以及俄文／简体中文后台。价格和里程保持统一口径。

[Image credits](../ASSET-CREDITS.md) · [Back to portfolio](../README.md)
