# MCRS – Modular Cash Register System

A modular cash register and order system for clubs, voluntary fire brigades, restaurants and similar
events. It runs on a PC or laptop on site; the waiters' phones are the order pads. Everything beyond a
small skeleton is a replaceable module.

**Current version:** [1.10.0](https://github.com/Philip44-0/mcrs/releases/latest) · all milestones
M00 to M10 done.

MCRS is not a certified fiscal cash register; check your local rules before using it for commercial
sales.

## What it does

- **Waiters** pick a table, tap items into a draft bill (with notes), send orders and close the bill
  when the guests pay (with change and tip), or note who pays later. Several groups at one table can split the bill: each pays or notes its own items. Tables with picked but unsent items are marked, and one button clears them. Guests who change tables take their items with them: a whole bill, two bills joined, or only some items can be moved. Orders that get no answer wait on the phone and go out
  by themselves later.
- **Items with choices:** "Schnitzel with chips" and "Schnitzel with salad", each with its own name
  and price, can share the stock of "Schnitzel". A choice can also count down a side such as
  "Chips". A choice without a price uses the price of its item.
- **Kitchen and bar** get tickets on a kitchen display and on one or more ESC/POS network printers,
  routed by rules (for example drinks to the bar printer).
- **Administrators** manage users and roles, menu, prices, stock, tables and settings; see reports
  with CSV and JSON export; mark noted bills as paid; cancel sent lines with a reason and a log;
  close the till at the end of the day (backup first); export and import the setup.
- Live updates on every phone, light and dark mode, English and German, installable as an app (with
  HTTPS).

## Getting started

| I want to …                        | Read                                                                                                                                 |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| run MCRS at an event or restaurant | [Deployment guide](https://github.com/Philip44-0/mcrs/blob/main/docs/deployment.md)                                                  |
| use HTTPS (install the app)        | [HTTPS guide](https://github.com/Philip44-0/mcrs/blob/main/docs/https.md)                                                            |
| update an installation             | [Deployment guide, section 9](https://github.com/Philip44-0/mcrs/blob/main/docs/deployment.md#9-updates) (`update-mcrs.cmd`)         |
| write my own module                | [Module author's handbook](https://github.com/Philip44-0/mcrs/blob/main/docs/module-authors.md)                                      |
| translate MCRS                     | [Translating](https://github.com/Philip44-0/mcrs/blob/main/docs/translating.md)                                                      |
| style a module                     | [Styling guide](https://github.com/Philip44-0/mcrs/blob/main/docs/styling.md)                                                        |
| make a release                     | [Releasing](https://github.com/Philip44-0/mcrs/blob/main/docs/releasing.md)                                                          |
| contribute                         | [Contributing](https://github.com/Philip44-0/mcrs/blob/main/docs/CONTRIBUTING.md)                                                    |
| check fiscal rules (RKSV)          | [Fiscal requirements](https://github.com/Philip44-0/mcrs/blob/main/docs/fiscal-requirements.md)                                      |
| understand the whole design        | [Specification](MCRS-Specification) (copy) · [in the repository](https://github.com/Philip44-0/mcrs/blob/main/docs/specification.md) |

## Installing in short

1. Install [Node.js](https://nodejs.org) 24 LTS.
2. Download `mcrs-vX.Y.Z.zip` from the [newest release](https://github.com/Philip44-0/mcrs/releases/latest),
   unpack it (for example to `C:\mcrs`), run `npm ci --omit=dev` there.
3. Double-click `start-mcrs.cmd`, open `http://localhost:3000`, create the administrator right away.
4. Phones open `http://<address of the PC>:3000`.
5. Later versions: close MCRS, double-click `update-mcrs.cmd`.

## Modules

| Module            | What it adds                                                      |
| ----------------- | ----------------------------------------------------------------- |
| `storage-sqlite`  | The database (required)                                           |
| `auth`            | Users, roles, login, the user admin page (required)               |
| `settings`        | The cog and the settings page (required)                          |
| `dialogs`         | Popups (required while `auth` needs them)                         |
| `catalog`         | Categories, sub-categories, items and their choices, with prices  |
| `tables`          | Table labels                                                      |
| `orders`          | Bills, orders, paying and noting (also a part of a bill)        |
| `stock`           | Remaining quantities, sides, sold out, restocking                |
| `back-button`     | The back button in the top bar                                    |
| `theme`           | Light, dark or like the device                                    |
| `i18n`            | Other languages and the language picker                           |
| `reorder`         | Moving entries in admin lists                                     |
| `import-export`   | The whole setup as one `.mcrs` file                               |
| `output`          | Routing tickets and receipts to printers and displays             |
| `kitchen-display` | The kitchen's screen at `/display`                                |
| `escpos-printer`  | One or more ESC/POS network printers                              |
| `reports`         | Revenue (day, item, category, waiter, table) and tips; export    |
| `cancellations`   | Cancelling sent lines with a reason and a log                     |
| `till`            | Closing the till at the end of the day, with a backup first       |
| `pwa`             | Installable app, app files on the phone, offline queue for orders |
| `daily-special`   | The handbook's example module (not installed by default)          |

Every optional module can be removed in `mcrs.config.json`; `npm run test:removal` checks that on
every change.

## Links

[Repository](https://github.com/Philip44-0/mcrs) ·
[Releases](https://github.com/Philip44-0/mcrs/releases) ·
[Issues](https://github.com/Philip44-0/mcrs/issues) ·
[Milestones](https://github.com/Philip44-0/mcrs/milestones) · License: GPL-2.0
