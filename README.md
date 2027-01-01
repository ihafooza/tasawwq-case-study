# Tasawwq — running a real business on ERPNext, WooCommerce and WhatsApp

Tasawwq is an Egypt–UAE trading company selling roughly 500 products across 40 categories, both in stock and by import order. I own the technical stack end to end: the ERPNext instance, the WooCommerce storefront, the automation that talks to customers and staff, and the servers all of it runs on.

This is what that looks like.

## The problem

The business ran on a storefront that knew nothing about inventory, and a back office that knew nothing about orders. Staff confirmed orders by hand over WhatsApp. Stock counts drifted because nothing reconciled the store against the warehouse. Nobody found out the site was down until a customer complained.

## What I built

### ERPNext as the real back office

ERPNext v15 on a self-managed Ubuntu server, with a custom Frappe app (`tasawwq_suite`, Python and JavaScript) carrying the business-specific parts: custom DocTypes, approval matrices, Arabic RTL print formats, and the integration endpoints the rest of the stack calls.

The app cut data-entry errors by roughly 80% by removing the hand-off between the storefront and the back office.

### Two-way sync between WooCommerce and ERPNext

Catalog, stock and orders move in both directions:

- **Store to ERP** — catalog sync and the most recent orders push over Tailscale HTTPS.
- **ERP to store** — customer confirmations, cancellations and address changes pull back every 60 seconds.

The direction matters. The hosting provider's CDN puts a browser challenge in front of inbound calls to the WordPress API, so every flow has to *start* from WordPress and push out. Designing around that constraint rather than fighting it is the reason the sync has stayed reliable.

### WhatsApp automation that runs daily operations

Two bots, both Node.js on the same server:

**Order confirmation.** The customer replies 1 to confirm, 2 to give a new address, 3 to cancel. One reminder after two hours, only inside business hours. A wrong number stops the reminders. General questions route to a human, and when a human replies the bot mutes itself for that customer for four hours so the customer never gets two answers. Shipping is quoted across six governorate zones, with the shipping line read from the order rather than recomputed.

**Staff attendance.** Check-in reminder at 09:00, check-out at 17:00, a daily report to management at 22:00 — with Fridays skipped, because it is the weekly day off. Duplicate and false check-ins are rejected at the API, not in the bot.

### A dashboard that tells you before a customer does

A NOC dashboard watches eleven classes of failure — site, ERPNext, both bots, cameras, the office TV, the DVR, the PBX, network latency, printers, backup age and disk — and messages the owner after two consecutive failed checks, and again on recovery.

It also exposes nine MCP tools (health, diagnosis, logs, orders, catalog, service restart, alerts) so an AI agent can diagnose and fix an incident without a login.

### The unglamorous parts

Linux administration, Supervisor and PM2 service management, MariaDB tuning, Nginx, cron-driven backups, Cloudflare and Tailscale for a zero-trust network with no public attack surface, CUPS thermal printing on an Xprinter calibrated to its 5.5 mm unprintable margin, and a barcode and waybill generator for the warehouse.

## One investigation worth mentioning

Over two days the store logged 31 cancellations. I traced 17 of them to checkout double-submits — including seven pairs of identical orders placed within two and a half minutes. The fix was idempotency at the order-creation boundary, not a UI change.

## Stack

ERPNext v15 · Frappe Framework · Python · Node.js · JavaScript · MariaDB · WooCommerce · WordPress · Linux · Nginx · Docker · PM2 · Supervisor · Cloudflare · Tailscale · WhatsApp (Baileys) · Telegram Bot API · n8n · MCP

## Contact

Ahmed Hafez — ihafooza@outlook.sa — [tasawwq.com](https://www.tasawwq.com)
