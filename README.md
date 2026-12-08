<div align="center">

# 🍸 BarakiBar Web PDA

**A lightweight point-of-sale and tab manager for small bars, running in the browser on any phone, tablet or PC on the local network.**

![.NET 6](https://img.shields.io/badge/.NET-6-512BD4?logo=dotnet&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-Web%20API-512BD4?logo=dotnet&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-EF%20Core-003B57?logo=sqlite&logoColor=white)
![SignalR](https://img.shields.io/badge/SignalR-live%20sync-0A7BBB)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?logo=javascript&logoColor=black)
![Responsive](https://img.shields.io/badge/UI-mobile%20first-2EA44F)

<img src="docs/preview.jpg" alt="BarakiBar Web PDA on a laptop, a tablet and a phone" width="860">

</div>

---

## The problem

Small bars and cafés usually keep track of tables, tabs and bills on paper, or pay for point-of-sale terminals that are more than they need. Paper has no running totals, no stock control and no history, and it can't be shared between the bartender and the floor staff.

**BarakiBar Web PDA** is a small web app that the whole team opens from their own phones. Orders, tables and bills update live on every device, stock is checked as items are ordered, and bills can be split, discounted or paid in part. It runs on one PC in the bar, needs no database server and works without an internet connection.

## Features

| | |
|---|---|
| 🪑 **Tables and bar tabs** | Fixed tables plus counter seats, and named bar tabs created on the fly for customers at the bar. Move a whole bill to another table. |
| 🧾 **Orders** | Add items from a categorised menu with search and category filters. Remove items added by mistake. |
| 💶 **Payments** | Pay the whole bill or only selected items, in cash or by card (card payments carry a 10% surcharge), with tips and percentage discounts. |
| 🧮 **Register** | Running totals for cash, card, tips and what is still pending. The register can only be closed when nothing is pending. |
| 📦 **Stock-aware menu** | Menu, prices and stock live in SQLite. Ordering an item takes one from stock, an out-of-stock item cannot be added, and removing an item puts it back. |
| 🔐 **Menu admin** | Password-protected editor to add, edit, search, deactivate or delete menu items, saved in one go. |
| ⚡ **Live sync** | Every change is pushed over SignalR, so all phones, tablets and PCs show the same state within a moment. |
| 📱 **Mobile first** | Responsive layout with a bottom navigation bar on phones and tablets, in portrait and landscape. |
| 🗂️ **Payment history** | Every settled bill is written to a dated CSV file for end-of-day checks. |

## How it works

```mermaid
flowchart LR
    subgraph Devices["📱 💻 Phones, tablets and PCs on the bar's Wi-Fi"]
        UI["Single-page UI<br/>HTML · CSS · vanilla JS"]
    end

    UI -- "REST /api/*" --> API["ASP.NET Core Web API<br/>Tables · Menu · Register · Admin"]
    API -- "RefreshAll" --> Hub["SignalR hub<br/>/barhub"]
    Hub -. "live push" .-> UI

    API -- "EF Core" --> DB[("SQLite · bar.db<br/>menu, prices, stock")]
    API -- "JSON state" --> State[("Data/BarsData.json<br/>tables, tabs, register")]
    API -- "CSV" --> History[("History/{date}/*.csv<br/>settled bills")]
```

The browser keeps almost no state of its own. After every action it asks the API for the affected views again, and the server tells every other device to do the same through a single SignalR `RefreshAll` message. That keeps all screens consistent without complex client-side syncing.

## Tech stack

| Layer | Technology |
|---|---|
| Backend | ASP.NET Core 6 Web API (controllers, dependency injection) |
| Real time | ASP.NET Core SignalR |
| Data | SQLite with Entity Framework Core 6 for the menu and stock; JSON and CSV files for bar state and history |
| Frontend | HTML, CSS and vanilla JavaScript (no framework), SignalR JS client |
| Tooling | Swagger / OpenAPI in development |

## Getting started

**Requirements:** the [.NET 6 SDK](https://dotnet.microsoft.com/download/dotnet/6.0) (the project targets `net6.0`).

```bash
git clone https://github.com/Nikolhs123/BarakiBar-Web-PDA.git
cd BarakiBar-Web-PDA
dotnet run --project Bar.WebApi
```

Or open `Bar.WebApi/Bar.WebApi.sln` in Visual Studio and press **Run**.

Then open **http://localhost:5123** on the PC. Swagger is available at `/swagger` while running in Development.

### Use it from phones and tablets

1. Find the PC's local IPv4 address: run `ipconfig` (Windows) and look for something like `192.168.1.113`.
2. On each phone or tablet, open `http://<that-address>:5123`, e.g. `http://192.168.1.113:5123`.
3. All devices must be on the same network. If they can't connect, allow the app through the PC's firewall.

### Admin password

The menu editor is protected by a shared password. The demo default is **`1234`**: change it before real use, either in `Bar.WebApi/appsettings.json` (`AdminSettings:Password`) or with an environment variable:

```bash
AdminSettings__Password="your-password" dotnet run --project Bar.WebApi
```

## API overview

| Area | Endpoints |
|---|---|
| **Tables** | `GET /api/tables` · `GET /api/tables/{id}` · `POST /api/tables` (new bar tab) · `POST /api/tables/{id}/name` · `POST /api/tables/{id}/items` · `POST /api/tables/{id}/pay-items` · `POST /api/tables/{id}/remove-items` · `POST /api/tables/{id}/close` · `POST /api/tables/{id}/move-to-table` |
| **Menu** | `GET /api/menu` (active items) · `GET /api/menu/all` · `GET /api/menu/categories` · `POST /api/menu` · `PUT /api/menu/{id}` · `DELETE /api/menu/{id}` |
| **Register** | `GET /api/register` · `POST /api/register/close` |
| **Customers** | `GET /api/customers` · `GET /api/customers/{name}` · `POST /api/customers` |
| **Admin** | `POST /api/admin/verify` |
| **Reservations** (API only) | `GET /api/reservations` · `POST /api/reservations` · `PUT /api/reservations/{id}/status` |
| **Live updates** | SignalR hub at `/barhub` (server sends `RefreshAll`) |

## Project structure

```text
BarakiBar-Web-PDA/
├── Bar.WebApi/                 ASP.NET Core app (open Bar.WebApi.sln)
│   ├── Controllers/            Tables, Menu, Register, Customers, Reservations
│   ├── AdminController.cs      admin password check
│   ├── BarHub.cs               SignalR hub
│   ├── Data/                   EF Core DbContext, MenuItem entity, seeder, bar state (BarsData.json)
│   ├── wwwroot/                single-page UI: index.html, app.js, styles.css
│   ├── bar.db                  SQLite database with the menu
│   └── Program.cs              startup: Kestrel on port 5123, EF Core, SignalR, static files
├── BarBillHolderLibrary/       domain model (Bar, Table, Bill, Item, Register) and file storage
└── docs/                       README assets
```

## Limitations and next steps

- **Two kinds of storage:** the menu and stock are in SQLite, while tables, tabs and the register are kept in a JSON file. Moving everything into one EF Core data layer is the natural next step.
- **Shared admin password:** there are no user accounts or roles yet.
- **Local network only:** it serves plain HTTP on the LAN by design. Exposing it beyond the bar would need HTTPS and proper authentication.
- **.NET 6 is out of support:** upgrading to .NET 8 LTS is planned.
