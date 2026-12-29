<p align="center"><img src="https://raw.githubusercontent.com/ormastes/simple/release/1.0.0/assets/brand/simple-iceman.svg" width="72" alt="Simple"></p>

# simple-restaurant

A restaurant and store web application written in [Simple](https://github.com/ormastes/simple). It doubles as a reference for the language's web stack: HTTP server, SQL database, server-side templates, sessions, CSRF protection, form validation and pagination.

Part of the Simple ecosystem: [simple](https://github.com/ormastes/simple) (language and compiler) and [simply](https://github.com/ormastes/simply).

## Features

- Menu templates for a restaurant (appetizers, mains, desserts, drinks) and a store (featured, regular, sale)
- Groups and items with prices in cents, availability rules and additional menus
- Orders and delivery with a status workflow, kitchen ticket formatting and email notifications
- Payment through a mock gateway (`desk_credit`, `gate_pay`, `store_checkout`)

## Status

Early (version 0.1.0). One path works end to end: a customer order.

**Works.** `main.spl` starts an HTTP server. `POST /order` stores an order in the data file (`restaurant.db`, Simple's embedded SQL engine), `GET /order/:id/status` reads it back, and the order is still there after a restart. A repeated create with the same `request_key` returns the first order; the same key with different content gets 409. An order that is not valid gets 400 and nothing is stored.

**How it was checked.** On Windows with the bootstrap seed interpreter and SDK sources at `414bab6fd07`. CI is set up to build `main.spl` and all specs natively on Linux x86-64; whether that works is shown by the CI result, not by this file.

**Limits of the order path**

- No TLS and no login. The server listens on `127.0.0.1:3001` by default (`app.sdn`) and answers one request at a time.
- Item names and prices come from the client. The server checks that they add up, but not against a menu.
- Order numbers count up, so anyone who can reach the server can read the table, items and total of any order. Notes are not returned.

**Not working yet**

- Every other route in `routes.sdn` gets 404: menu pages, admin pages, payment and delivery. `controllers/{admin,menu,order,payment,delivery}_controller.spl`, `services/email_service.spl` and the models other than `models/order.spl` still use the pre-1.0 `std.database` and `std.web_framework` APIs.
- Only the `orders` table is created. The embedded SQL engine refuses the other tables as written in `db/migrations.spl` (`DEFAULT (datetime('now'))`, `FOREIGN KEY`).
- `std.web_framework.app.WebApp` is not used, because its `start()` in this SDK does not open a socket.
- The payment gateway is a mock (`mock_gateway_charge` in `models/payment.spl`). No payment provider is connected, and the payment routes are not served.

## Quick start

Run these from the repository root, with the Simple SDK installed. Start the server:

```sh
simple run main.spl
```

An order is a form with these fields:

| Field | Content |
|-------|---------|
| `request_key` | Required, chosen by the client, at most 100 bytes. Send the same key when you repeat a request |
| `items_json` | Required, for example `[{"name":"Soup","unit_cents":900,"qty":2}]` |
| `subtotal` | Required, the sum of `unit_cents` * `qty` |
| `table_number`, `notes` | Optional text |

```sh
curl http://127.0.0.1:3001/order --data-urlencode request_key=order-1 \
  --data-urlencode table_number=T4 --data-urlencode subtotal=1800 \
  --data-urlencode 'items_json=[{"name":"Soup","unit_cents":900,"qty":2}]'
curl http://127.0.0.1:3001/order/1/status
```

The standalone workflow check needs no server:

```sh
simple compile tests/standalone_workflow_check.spl --format=smf -o restaurant_workflow.smf
```

The package entry point is `main.spl` (see `package.sdn`).

## Layout

| Path | Contents |
|------|----------|
| `main.spl`, `routes.sdn`, `app.sdn` | Entry point, routes, app configuration |
| `models/`, `controllers/`, `services/`, `db/` | Domain models, request handlers, email service, migrations |
| `views/`, `public/` | HTML templates and static assets |
| `test/`, `tests/` | Integration and system specs, standalone workflow check |
| `scripts/` | Native spec conversion, live order check, packaging |
| `doc/` | Guide, specs and screenshots |

## Screenshots

| Liquid Dark | Aqua Light |
|---|---|
| ![POS, Liquid Dark theme](doc/screenshots/restaurant_pos_liquid_dark.png) | ![POS, Aqua Light theme](doc/screenshots/restaurant_pos_aqua_light.png) |

## Testing

Specs live in `test/02_integration/app/restaurant_webapp_spec.spl` and `test/03_system/app/enterprise/restaurant_vertical_spec.spl`.

`test/02_integration/app/order_http_restart_spec.spl` places orders over HTTP and reads them back after a restart. `restaurant_webapp_spec.spl` only checks that expected text is present in the source files.

CI (`.github/workflows/ci.yml`) checks the manifest, compiles `tests/standalone_workflow_check.spl`, and builds `main.spl` and every spec natively with the newest released compiler that qualifies. `std.spec` itself does not build natively, so `scripts/native_specs.shs` first turns the specs into plain modules. A copy with one wrong expectation must fail. Then `scripts/live_order_check.shs` starts the built server, places an order with curl, kills the server, starts it again and reads the order back. Any failure fails the job.

## License

Apache-2.0. See [LICENSE](LICENSE).
