# Simple Restaurant/Store Web App (`simple-restaurant`)

**Canonical repository:** https://github.com/ormastes/simple-restaurant  
**License:** Apache-2.0 (`LICENSE`)  
**Issue Tracker:** https://github.com/ormastes/simple-restaurant/issues  

**Simple web infra test vehicle** — exercises `web_framework`, `http_server`, `database/sql`, template SSR, sessions, CSRF, form validation, and pagination.

## Provenance

- **Donor repository:** `https://github.com/ormastes/simple` (`release/1.0.0` at `3b2f68390a7fe343dfd8b7dcce7f36a4a206ac4a`, path `examples/06_io/restaurant_webapp/`)
- **Legacy status in `ormastes/simple`:** Frozen in Phase 1 (new changes and issues belong here)
- **Tested SDK:** `rc-1.0.0-rc.74` (`linux-aarch64`, Phase-3b `compile --format=smf`)

## Standalone Check (`rc-1.0.0-rc.74`)

From an installed `rc-1.0.0-rc.74` SDK root:

```sh
bin/simple compile /path/to/simple-restaurant/tests/standalone_workflow_check.spl --format=smf -o /tmp/restaurant_workflow.smf
```

> **Note (Phase 2 migration items):** `models/*.spl` currently reference pre-1.0 `std.database` (`Column`, `ColumnType`, 2-arg `Repository.find_where`) and `form_validation` (`Required`, `MinLength`, `MaxLength`) signatures, and Phase-3b `native-build` requires checkout-local SCV inventory (`SCV-E-ADMISSION`). Full `main.spl` native build and runtime HTTP/DB execution are tracked for Phase 2 once `models/*.spl` are updated to 1.0 stdlib APIs and Stage-4 CLI / external `native-build` is deployed.

## Features

- **Templates:** Default restaurant (`appetizers`/`mains`/`desserts`/`drinks`) and store (`featured`/`regular`/`sale`)
- **Groups & Items:** Menu categories, pricing in cents, availability rules, additional menus
- **Orders & Delivery:** Order creation, status workflow, kitchen sticker formatting, email notifications
- **Payment:** Mock gateway (`desk_credit`, `gate_pay`, `store_checkout`)

## Visual Gallery

`1280x800` Pure-Simple Engine2D captures showing the Mains & Grill POS menu, live Table 04 order ticket (`Subtotal`, `Tax 8.5%`, `TOTAL DUE $106.33`), kitchen prep status card, and `studio_icon_catalog_v2` icons (`>= 16.5:1` WCAG AAA body contrast).

| Theme | Preview |
|---|---|
| **Liquid Dark** | ![Simple Restaurant POS Liquid Dark](doc/screenshots/restaurant_pos_liquid_dark.png) |
| **Aqua Light** | ![Simple Restaurant POS Aqua Light](doc/screenshots/restaurant_pos_aqua_light.png) |

