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

Early (version 0.1.0). The standalone workflow check compiles with the Simple SDK. A full native build of `main.spl` and runtime HTTP/DB execution are pending: `models/*.spl` still use pre-1.0 `std.database` and form-validation signatures and need updating to the 1.0 standard library.

## Quick start

With the Simple SDK installed, compile the standalone workflow check:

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
| `doc/` | Guide, specs and screenshots |

## Screenshots

| Liquid Dark | Aqua Light |
|---|---|
| ![POS, Liquid Dark theme](doc/screenshots/restaurant_pos_liquid_dark.png) | ![POS, Aqua Light theme](doc/screenshots/restaurant_pos_aqua_light.png) |

## Testing

Specs live in `test/02_integration/app/restaurant_webapp_spec.spl` and `test/03_system/app/enterprise/restaurant_vertical_spec.spl`. CI (`.github/workflows/ci.yml`) verifies the manifest and builds against the Simple SDK.

## License

Apache-2.0. See [LICENSE](LICENSE).
