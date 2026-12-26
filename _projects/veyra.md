---
title: "Veyra"
excerpt: "Backend for a multi-brand fashion marketplace, social platform and Shopify app."
header:
  teaser: /assets/images/VeyraLogoTPWhite.png
---

Veyra is a fashion marketplace and social platform where users buy from
independent brands and share posts to a common feed. Brands join by
installing Veyra's Shopify app. I'm the primary backend developer on a small
team, working across the Shopify integration, the API, the infrastructure
and the React Native client.

#### Moving Checkout from Stripe to Shopify

To get onto the Shopify App Store, I replaced our Stripe Connect payments
with Shopify checkout. A multi-brand cart is split into one Shopify cart per
brand, built on the server so the client can't change prices. Orders,
refunds and Veyra's commission, billed through Shopify's usage-based app
pricing, all sync back through webhooks.

#### Reliable Webhook Processing

Each webhook is recorded before it's processed, so a repeated delivery has
no effect the second time. A scheduled reconciliation job compares Veyra's
orders with Shopify's and fixes any that a failed webhook left wrong.

#### Brand Account Deletion

A brand that leaves goes through a state machine: Shopify confirms the
uninstall, the brand gets a grace period, and then its data is permanently
removed. Webhooks and cron jobs drive each step, and the brand gets an email
at every stage.

{% include figure image_path="/assets/images/brand-deletion-states.png" alt="Brand deletion state machine diagram" %}

#### Running It in Production

I built the operations tooling: maintenance mode, database restores from
backup (re-applying account deletions made after the backup), one-click
rollbacks to earlier builds, and CI that tests each deploy against the
current production schema.

---

*Veyra is a live production platform; implementation details beyond what's
described here are kept private.*