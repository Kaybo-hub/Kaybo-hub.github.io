---
title: "Veyra"
excerpt: "Backend architecture for a multi-brand fashion marketplace and social platform."
header:
  teaser: /assets/images/VeyraLogoTPWhite.png
---

Veyra is a fashion marketplace and social platform where users browse and
purchase clothing and accessories from independent brands, and both users and
brands can post content to a shared feed. I'm the primary backend
developer on a small team, working across the Shopify/Stripe
integration, the API layer, and the React Native client.

Since the codebase is proprietary, this page focuses on some of 
the systems I designed and the problems they solve, rather than source code.

#### Preventing Overselling During Checkout

Two buyers can attempt to purchase the last unit of an item at the same
moment. Rather than relying on a simple stock decrement (which is vulnerable
to race conditions under concurrent load), checkout uses **Shopify draft
orders as a reservation mechanism**: starting checkout creates a draft order
that holds the inventory, so a second buyer sees the item as unavailable
immediately rather than discovering a conflict after payment.

#### Reliable Webhook Processing

Stripe and Shopify webhooks both notify Veyra of events that need to update
multiple systems atomically - a payment succeeding has to update order status,
release or finalize inventory, and trigger brand notifications, all without
leaving data in an inconsistent state if one step fails midway.

Webhook handling is structured as a **two-phase commit**: the first phase
records the incoming event and validates it; the second phase applies the
side effects. A **reconciliation cron job** runs on a schedule to catch and
retry any webhook that didn't complete its second phase - for example, if
Stripe's webhook arrived but a downstream service was briefly unavailable.

#### Brand Account Deletion

When a brand chooses to leave the platform, the deletion isn't instant -
it has to wait for Shopify's app uninstall to be confirmed, give a grace
period in case the brand reconsiders, and only then permanently remove data.
This is modeled as an explicit state machine:

{% include figure image_path="/assets/images/brand-deletion-states.png" alt="Brand deletion state machine diagram" %}

Each transition is driven by either a webhook confirmation or a scheduled
cron job, and the brand owner receives an email at each stage so the process
is never silent.

#### Full-Stack Feature Ownership

For features like `available_when_sold_out` - letting a brand keep a
sold-out item visible and orderable as backorder - I worked the entire
stack end to end: reading Shopify's `inventoryPolicy` field, extending the
database schema to track the setting per product, exposing it through the
API, and wiring it into the React Native storefront so customers see the
correct purchase state in real time.

---

*Veyra is a live production platform; implementation details beyond what's
described here are kept private.*