# System Architecture

## Purpose
- Provide a concise architecture reference for service boundaries, ownership, and major flows.
- This describes the intended MVP design. Product rules live in `product-definition.md`.

## System Overview
MyAIWolt has two parts: a React single-page app in `frontend/` and one Node process in
`backend/` that serves both REST and Socket.IO. Data is kept in JSON files on the backend.

```
Browser (React)
   |  REST: initial loads and all writes
   |  Socket.IO: live order updates, server to client
   v
Backend: route -> controller -> service -> repository interface -> JSON files
```

REST is the only way to change data. Socket.IO only tells clients what changed, so
validation lives in one path and a missed event is recovered by fetching again.

## Frontend Constraints
- React 19, Vite, TypeScript, and Tailwind CSS v4. Styling follows
  `../.claude/rules/ui-and-styling.md`.
- Mobile-first: base styles target a 375px screen, and larger layouts are added with
  breakpoints.
- `localStorage` holds only the role and the selected customer name or restaurant id.
- The role is set once and never changed by the app. Routes of the other role redirect to the
  current role's view. Only clearing browser data resets it.
- The cart is kept in memory, so a reload empties it.
- The client shows a running total, but the server's total is the one that counts.
- All REST and socket calls go through one API layer; components do not call them directly.
- Shared API types live in `frontend/src/types/`.

## Primary Components

### Backend layers
Each layer calls only the one below it. Folders are singular, per the naming rule.

| Layer | Location | Responsibility |
|---|---|---|
| Route | `backend/src/route/` | Map URLs to controllers |
| Controller | `backend/src/controller/` | Validate input, call a service, shape the HTTP response |
| Service | `backend/src/service/` | Business rules: totals, status changes, name matching; publish order events |
| Model | `backend/src/model/` | Entity types and the allowed status changes |
| Repository | `backend/src/repository/` | Storage interfaces and their JSON implementations |
| Socket | `backend/src/socket/` | Manage rooms and send the order events services publish |

The React app is the "view" in MVC.

### Data model

| Entity | Fields |
|---|---|
| `Customer` | `name`, `address`, `createdAt` |
| `Restaurant` | `id`, `name`, `description`, `menu` (list of `MenuItem`) |
| `MenuItem` | `id`, `name`, `description`, `price` |
| `Order` | `id`, `customerName`, `address`, `restaurantId`, `restaurantName`, `items` (list of `OrderItem`), `total`, `status`, `createdAt`, `updatedAt` |
| `OrderItem` | `menuItemId`, `name`, `price`, `quantity` |

- `price` and `total` are integers in agorot (1/100 of a shekel), which avoids rounding
  errors.
- Timestamps are ISO 8601 strings in UTC.
- An order copies the address, names, and prices, so later changes do not alter it.

### Storage
- Services depend on `CustomerRepository`, `RestaurantRepository`, and `OrderRepository`.
  All methods are asynchronous, even though JSON storage is simple, so a database can
  replace it.
- `backend/src/index.ts` chooses the implementation. Moving to a database means adding new
  implementations and changing that file, not controllers or services.
- Each entity has one file in `DATA_DIR`: `customer.json`, `restaurant.json`, `order.json`.
- Writes to a file run one at a time. Each writes a temporary file and then renames it, so a
  crash cannot leave half-written data.
- On start, the 10 seeded restaurants are written only if `restaurant.json` does not exist.

### REST API

| Method and path | Purpose | Success | Specific errors |
|---|---|---|---|
| `GET /api/customer?name=` | Find a customer by name | `200` | `404` name not known |
| `POST /api/customer` | Create a customer from `name` and `address` | `201` | `409` name already exists |
| `GET /api/restaurant` | List restaurants, without menus | `200` | — |
| `GET /api/restaurant/:id` | Get one restaurant with its menu | `200` | `404` |
| `POST /api/order` | Place an order from `customerName`, `restaurantId`, and `items` (`menuItemId`, `quantity`) | `201` | `404` unknown customer or restaurant; `422` item not on the menu |
| `GET /api/order?customerName=` | A customer's orders, newest first | `200` | — |
| `GET /api/order?restaurantId=` | A restaurant's waiting orders, oldest first | `200` | — |
| `PATCH /api/order/:id/status` | Change an order's `status` | `200` | `404`; `409` change not allowed |

- Malformed input returns `400` on every endpoint. `GET /api/order` requires exactly one of
  its two filters.
- The client never sends prices or totals.
- During the dev loop, the detailed contract is `.orchestrate/api-contract.yaml`.

### Socket.IO events

| Event | Direction | Payload | Meaning |
|---|---|---|---|
| `order:join` | Client to server | `{ customerName }` or `{ restaurantId }` | Receive events for this customer or restaurant; replaces any earlier join |
| `order:created` | Server to client | `Order` | A new order was placed |
| `order:updated` | Server to client | `Order` | An order's status changed |

Rooms are `customer:<normalized name>` and `restaurant:<id>`. Both order events go to both
of the order's rooms.

## Data Flow

**Customer sign-up**
1. The customer enters a name, and the client calls `GET /api/customer?name=`.
2. If found, the client stores the name and opens the restaurant list.
3. If `404`, the client asks for an address, calls `POST /api/customer`, and then continues.

**Placing an order**
1. The client sends `POST /api/order`.
2. The service loads the customer and restaurant, checks the items against the menu, copies
   names, prices, and address, calculates the total, and saves the order as `settled`.
3. After the save succeeds, the service publishes `order:created` and the waiting restaurant
   view shows it.

**Changing a status**
1. The restaurant view sends `PATCH /api/order/:id/status`.
2. The service checks and saves the change as one step per order, so two simultaneous
   changes cannot both succeed from the same status.
3. After the save succeeds, the service publishes `order:updated` and the customer's page
   shows the new status.

**Connecting and reconnecting**
1. The client connects and sends `order:join`, then loads its list over REST. Joining first
   means no order is missed between the two.
2. It merges events by order `id`, keeping the version with the latest `updatedAt`.
3. After a reconnect it repeats both steps.

## Auth
- There is no authentication or authorization. The server trusts the name or restaurant id
  it receives.
- Anyone who can reach the API can read any customer's address and orders, or change any
  order's status. Run the MVP only locally or on a trusted network, with test data.
- Names are normalized (trimmed, case-insensitive) in the customer service, the one place
  that decides whether two names match.
- CORS allows only `FRONTEND_URL`. This limits browsers, and is not access control.

## External Dependencies
- No third-party services are called at runtime.
- Main libraries: Express 5 and Socket.IO on the backend; React, `socket.io-client`,
  `sonner`, and `lucide-react` on the frontend.
- Tests use Vitest, React Testing Library, Supertest, and Playwright.
- Configuration comes from environment variables:

| Variable | Used by | Purpose |
|---|---|---|
| `PORT` | Backend | Port for REST and Socket.IO |
| `FRONTEND_URL` | Backend | Allowed CORS origin |
| `DATA_DIR` | Backend | Folder for the JSON files; tests use a temporary one |
| `VITE_API_URL` | Frontend | Backend base URL |

## Operational Concerns
- **Errors:** every failed REST call uses the response shape and status codes in the
  `error-handling` skill. The frontend shows failures as toasts that name the failed action.
- **Logging:** structured logs with `requestId` and the operation name. Do not log
  addresses.
- **Monitoring:** none in the MVP beyond the logs.
- **Retries:** Socket.IO reconnects automatically. The client does not retry placing an order
  by itself, because that could create a duplicate; the place-order button is disabled while
  a request is running.
- **Bad data:** if a JSON file cannot be read, the backend stops with a clear error and does
  not overwrite the file.
- **Scale:** run exactly one backend process. JSON writes and Socket.IO rooms are not shared
  between processes; running more requires a database and a Socket.IO adapter.

## Change Log
- 2026-12-20 — Initial MVP architecture: React and Vite frontend, Express and Socket.IO
  backend, JSON storage behind repository interfaces, no authentication.
