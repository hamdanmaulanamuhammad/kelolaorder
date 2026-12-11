# KelolaOrder

Multi-tenant POS and order management for online sellers. Each store gets a cashier, stock, orders, reports, and its own webstore on its own domain.

![KelolaOrder](assets/preview.png)

**Role** Fullstack Developer · **Company** ShidiqCorp · **Status** Live, in active development · **Site** [kelolaorder.id](https://kelolaorder.id)

## Features

- Cashier, orders, payments, and returns
- Multi-warehouse stock, stock opname, and purchase orders
- Raw materials and bills of materials with cost of goods (HPP)
- Profit and loss, product, and customer reports, with Excel export and import
- Per-store webstores on custom domains, with banners, blog, and customer groups
- Shipping rates through KiriminAja
- Store wallets, affiliate codes, and commissions
- WhatsApp notifications for new orders and payments
- MCP server for the blog, so AI assistants like Claude can draft, illustrate, schedule, and publish articles

## What I worked on

I'm the main developer of the store app, plus parts of the platform console that manages stores, suspensions, and billing.

On the platform side I also built the **MCP server** for KelolaOrder's blog. It lets an AI assistant work on articles directly:

- Tools to list, create, update, and delete articles, reuse existing tags, and upload images
- Named access tokens managed from the platform console
- Every change made through MCP is recorded in the admin audit log

## Stack

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=laravel%2Cphp%2Ctailwind%2Cmysql&theme=dark">
  <img src="https://skillicons.dev/icons?i=laravel%2Cphp%2Ctailwind%2Cmysql&theme=light" alt="Laravel, PHP, Tailwind CSS, MySQL">
</picture>

<sub>Also: Livewire, Octane</sub>

> Source code is private and owned by ShidiqCorp. This repository is a project overview.
