# Glossary

## Purpose
- Define canonical domain terms and approved short forms used across code, API routes, docs, and plans.

## Core Terms

### Entities

| Term | Meaning | Use in code | Do not use |
|---|---|---|---|
| Customer | A person who orders food, identified by name | `customer` | user, client, buyer |
| Restaurant | A business that has a menu and handles orders | `restaurant` | store, shop, venue |
| Menu | All the menu items one restaurant offers | `menu` | catalog |
| Menu item | One dish or product on a menu, with a price | `menuItem` | product, dish |
| Cart | Items a customer has selected but not yet ordered; exists only in the browser | `cart` | basket, bag |
| Order | A customer's placed request to one restaurant | `order` | purchase |
| Order item | One line of an order: a menu item's name, price, and quantity when the order was placed | `orderItem` | line item |

### Attributes and concepts

| Term | Meaning | Use in code | Do not use |
|---|---|---|---|
| Name | The display name a customer types; it is their identity | `name`, or `customerName` outside the customer entity | username, nickname |
| Address | Where a customer wants orders delivered; given at sign-up and copied to each order | `address` | location |
| Role | Which side of the app is in use: `customer` or `restaurant`; fixed once chosen | `role` | mode, user type |
| Customer view | The screens for browsing, ordering, and following orders | — | user view |
| Restaurant view | The screen where a restaurant handles its waiting orders | — | admin, dashboard |
| Waiting order | An order in `settled` or `accepted` | — | open order, pending order |
| Seed | The predefined restaurants and menus loaded on first start | `seed` | mock, demo data |
| Repository | The interface services use to read and store an entity | `<Entity>Repository` | DAO, store |

### Order status

The field is `status`. "Mode" and "state" are not used for it.

| Status | Meaning |
|---|---|
| `settled` | Placed by the customer; the restaurant has not answered yet. It does not mean paid. |
| `accepted` | The restaurant is preparing the order |
| `ready` | The food is prepared. Final in the MVP. |
| `declined` | The restaurant refused the order. Final. |

Allowed changes between statuses are defined in `product-definition.md`, under Order rules.

### Reserved terms

| Term | Meaning |
|---|---|
| Wolter | The courier who delivers an order. Not part of the MVP. |

## Naming Alignment
- Keep this glossary aligned with naming decisions in `../.claude/rules/naming.md`.
- If a new domain term is introduced, add it here before broad usage.
- Avoid synonyms for existing terms unless explicitly approved and documented here.
