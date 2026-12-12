---
sidebar_position: 1
---

# Dashboard

The Dashboard is the home screen of your artist portal — the first page you land on after logging in. It gives you an at-a-glance view of your catalog and, once you've set up payments, your on-chain revenue.

> 📷 **Screenshot needed:** the Dashboard overview.

## Getting around

The dashboard navigation is the **icon rail on the left**. Hover any icon to see its label. From top to bottom: Dashboard, Catalog, New Release, Storefront, Fan Club, Treasury, and Settings. At the bottom of the rail, the question-mark icon opens these docs in a new tab, and the toggle below it switches between light and dark mode.

## First login: choose your chain

The first time you open the dashboard on a new server, you're asked to **choose your chain** — the blockchain your Fan Club, Storefront, and Treasury will run on. The dashboard waits behind this step until you pick one, and your node briefly restarts to apply it. You can change it later in [Settings](./settings.md).

## What's on the Dashboard

### Station Setup

Until your station is fully set up, the top of the Dashboard shows a **Station Setup** card with four steps: **Settings**, **First release**, **Station Shop** and **Fan Club**. A step gets a check mark once it's done, and each step's name links to the page where you do it. Settings counts as done once your display name and namespace are saved. The card goes away when all four are done, or when you choose **Dismiss**; your browser remembers that choice.

### Catalog stats

Two cards summarize your catalog:

- **Total Albums** — how many albums are in your catalog, including Staged and Disabled ones
- **Total Tracks** — total tracks across all albums

Manage these in [Catalog](./catalog.md), and add more through [New Release](./new-release.md).

### Wallet status

A wallet indicator in the top-right shows whether your crypto wallet is connected. Connecting a wallet is what unlocks the on-chain features — [Fan Club](./fan-club.md), [Storefront](./storefront.md), and [Treasury](./treasury.md). Click it to see your EVM address and your Kusama Hub address, copy either one, or disconnect.

### Revenue and transactions

Once you've set up a [Fan Club](./fan-club.md) or [Storefront](./storefront.md), the Dashboard adds an on-chain finance view:

- **Revenue overview** — income totaled across your Fan Club and Storefront.
- **Transaction log** — a chronological feed of on-chain activity. Each entry shows the date, the type (Fan Club donation, album sale, track sale, or rental), the amount and token, the fan or buyer's wallet, and a link to view it on the block explorer. Summary cards break out Fan Club income, Storefront income, and total transaction count, and you can filter the feed by type: Fan Club, Album sales, Track sales, or Rentals.
- **Export income statement (CSV)** — download your transactions as a CSV for your own records. Export everything, or narrow it to a single stream (for example Fan Club income or product sales) using the type filter.

:::note
The CSV is an income statement **for your records only — it is not a tax document and is not for filing.**
:::

Per-contract breakdowns also live on the Fan Club and Storefront pages, and you manage the money itself from [Treasury](./treasury.md).
