# Volvo Used Cars · Inventory and Enquiry Platform

**Turning structured vehicle information into a searchable sales experience.**

[Open inventory](https://volvousedcar.com/en/used-cars/) · [Back to portfolio](../README.md)

![Public vehicle inventory filtered to XC70](../assets/volvo-inventory.png)

*Public inventory filtered to XC70; captured on 26 November 2026.*

## The business problem

A vehicle catalogue needs more than attractive cards. Buyers need useful filters and consistent specifications, while staff need to update stock, images and translated copy without publishing unfinished changes.

## What I built

- A six-language public vehicle catalogue with search, model and attribute filters, sorting and vehicle detail pages.
- A Chinese admin interface for vehicle editing, media, enquiries and publishing.
- A controlled workflow from draft editing through preview and confirmed publication.
- Public inventory queries based on publication snapshots rather than unfinished editing records.
- AI translation handling that protects model identifiers, numbers and technical units, with quality checks and review steps.
- Enquiry storage and configurable notification handling to connect catalogue browsing with staff follow-up.

## A design decision that matters

**Public content has an explicit version.** A vehicle's published details and image metadata are captured together. Staff can continue editing without immediately altering the customer-facing listing.

**Translation must preserve facts.** Model codes, units and numeric values are treated as protected information. Translation is useful only when the description remains consistent with the underlying vehicle data.

## Technology

TypeScript · React · Next.js App Router · Node.js · MySQL/MariaDB · Drizzle · S3-compatible object storage · Sharp · Vitest · Playwright

## What to explore

Use the inventory filters, open a vehicle and switch languages. The flow demonstrates how structured data, localization and enquiry entry points work together.

This is an independent dealer application. The project title identifies the vehicle focus; it does not claim manufacturer affiliation.

**中文摘要：** 车辆库存与询盘平台，提供搜索筛选、六语言详情、中文后台、图片处理及确认发布流程。通过发布快照隔离编辑与前台展示，并在 AI 翻译中保护车型、数字和技术单位。

[Image credits](../ASSET-CREDITS.md) · [Back to portfolio](../README.md)
