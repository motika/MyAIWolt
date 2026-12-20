# Product Definition

## Purpose
- Define what the MyAIWolt MVP does, for whom, and how we know it is done.
- This file is the source for scope and acceptance criteria. Technical design lives in
  `architecture.md`; domain terms are defined in `glossary.md`.

## Product Vision
MyAIWolt is a Wolt-style food delivery app. A customer browses restaurants, orders from a
menu, and watches the order progress live, while the restaurant handles it from its own
view. The MVP covers the path from browsing to an order being ready or declined.

## Problem Statement
- Customers ordering directly from restaurants have to find each menu separately, and do
  not know whether their order was accepted or when it is ready.
- Restaurants need one up-to-date list of the orders waiting for them, and a simple way to
  tell the customer what is happening.

## Value Proposition
- **Customer:** every restaurant and menu in one place, ordering in a few taps, and live
  status without refreshing.
- **Restaurant:** new orders appear immediately, and one tap updates the customer.

## Product Scope
- In scope:
  - **Role choice:** on first load, choose customer or restaurant. The choice is permanent in
    that browser.
  - **Customer sign-up:** enter a name. A name not seen before also requires an address; a
    known name continues as that customer.
  - **Restaurant entry:** pick one of the predefined restaurants from a list.
  - **Customer view:** restaurant list, menu per restaurant, cart with quantities, placing
    an order, and an order history with live status.
  - **Restaurant view:** live list of waiting orders, with actions to accept, decline, or
    mark as ready.
  - **Seed data:** 10 predefined restaurants, each with a menu.
  - **Layout:** responsive, mobile-first.
- Out of scope:
  - Wolter (courier) view, delivery tracking, and any status after `ready`
  - Payment
  - Authentication, passwords, and access control
  - Switching between the customer and restaurant roles
  - Editing an address after sign-up
  - Order notes, and editing or cancelling an order after it is placed
  - Adding or editing restaurants and menus in the app
  - Chat, ratings, search, filters, and push notifications

### Order rules
- An order contains items from exactly one restaurant, each with a quantity of at least 1.
- A new order starts as `settled`. Only these status changes are allowed:

| From | To |
|---|---|
| `settled` | `accepted`, `declined` |
| `accepted` | `ready` |
| `ready` | none (final) |
| `declined` | none (final) |

- Waiting orders are those in `settled` or `accepted`. Orders that become `ready` or
  `declined` leave the restaurant's list but stay in the customer's history.
- An order keeps the item names, prices, and address it was placed with.

### Identity rules
- The name is the identity: anyone who types a name becomes that customer and can see its
  address and order history. This is accepted for the MVP, so use test data, not real
  addresses.
- Names are compared after trimming spaces and ignoring case, so `Dana` and ` dana ` are
  the same customer.

## Target Users
- Primary users: customers ordering food, mostly on a phone.
- Secondary users: restaurant staff handling incoming orders on a phone, tablet, or
  desktop.

## Acceptance Criteria
Each criterion must be provable by a test.

**Quality**
- AC01 — Quality gates: `npm run typecheck` is clean and the unit and e2e suites pass.
- AC02 — Responsive: at 375px and 1280px wide, the customer and restaurant views have no
  horizontal scrolling and their main actions are visible and usable.

**Identity**
- AC03 — Role choice: with empty `localStorage`, the app shows the customer/restaurant
  choice before any other view.
- AC04 — New customer: an unknown name requires an address; submitting both creates the
  customer and opens the restaurant list. An empty name or address is rejected with a
  message.
- AC05 — Returning customer: a known name, in any letter case or with surrounding spaces,
  opens the restaurant list without asking for an address and shows that customer's orders.
- AC06 — Remembered identity: after a reload, the chosen role and customer or restaurant
  are still active.
- AC07 — Fixed role: once a role is chosen, the app offers no way to switch it, and opening
  a URL of the other role's view returns to the current role's view.

**Customer view**
- AC08 — Restaurant list: on a fresh install, the list shows exactly 10 restaurants.
- AC09 — Menu: opening a restaurant shows its menu, with a name and price for each item.
  Every seeded restaurant has at least 5 items.
- AC10 — Cart: adding, removing, and changing the quantity of items updates the total. The
  order cannot be placed while the cart is empty.
- AC11 — One restaurant per order: adding an item from a second restaurant asks for
  confirmation before replacing the cart; declining leaves the cart unchanged.
- AC12 — Place order: placing an order creates it as `settled` with the customer's address
  and a total calculated by the server, then empties the cart.
- AC13 — Order history: "My orders" lists all orders for the current customer, newest
  first, and no orders of other customers.
- AC14 — Live status: when a restaurant changes an order's status, the customer's open page
  shows the new status within 2 seconds, without a reload.

**Restaurant view**
- AC15 — Waiting orders: the view lists only the selected restaurant's `settled` and
  `accepted` orders, oldest first, each with customer name, address, items, quantities, and
  total.
- AC16 — Live orders: a new order appears in the open restaurant view within 2 seconds,
  without a reload.
- AC17 — Status actions: a `settled` order offers accept and decline, and an `accepted`
  order offers only ready.
- AC18 — Invalid change: the API rejects any status change not listed in the order rules
  with `409` and leaves the order unchanged.

**Reliability**
- AC19 — Persistence: customers and orders are still there after a backend restart, and the
  restart does not duplicate the seeded restaurants.
- AC20 — Invalid order: the API rejects an order with no items, an invalid quantity, or an
  item that is not on the restaurant's menu, and saves nothing.
- AC21 — Failed request: if placing an order fails, the customer sees an error message and
  the cart keeps its items.
- AC22 — Reconnect: after a lost connection is restored, open views show changes made while
  disconnected, without a reload.
