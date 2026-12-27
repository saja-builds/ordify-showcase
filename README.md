![Ordify](images/hero.png)

# Ordify

**A restaurant AI project: one website that runs a whole restaurant.**

Guests scan a QR code on their table, see the menu on their phone and order. The order goes straight to a live kitchen screen. Owners manage the menu, stock, money, staff and loyalty points. One copy of the project serves many restaurants, and each restaurant only ever sees its own data.

> The source code is private. It is available on request.

## Highlights

| What | Result |
|---|---|
| **Tests** | 29 automated tests |
| **Multi-restaurant** | Every page and action checks which restaurant it belongs to, on the server |
| **AI assistant** | Answers only from the real menu, and every dish it names is checked against the database |
| **Reliability** | An order sent twice is saved once, and two taps on the same kitchen order never skip a step |

## What it does

**Guests**
- Menu by category with photos, sizes, add-ons and "remove" options
- Cart, review step and a live page that follows the order from received to ready
- "Ask the house" menu assistant powered by Gemini
- Optional account with order history, favourites, quick reorder and points
- Download or delete their own data at any time

**Kitchen**
- Three columns, New, Cooking and Ready, with one tap to move an order on

**Owners and staff**
- Overview of today's sales and what needs attention
- Menu editor, tables with printable QR codes, and stock that updates with every sale
- Money reports with a 14-day chart, best sellers and refunds
- Team roles, clock in and out, hours and pay rates
- Loyalty rules and restaurant branding

**Platform admin**
- Add and pause restaurants, set plans and answer support messages
- Sees totals, never guest names or emails

## Screenshots

**Home page**

![Home page](images/home.png)

| Guest cart | Live order tracking |
|---|---|
| ![Guest cart](images/guest-cart.png) | ![Live order tracking](images/order-tracking.png) |

**Owner overview**

![Owner overview](images/owner-overview.png)

**Money reports**

![Money reports](images/money.png)

**Stock that updates with every sale**

![Stock](images/stock.png)

## Security and privacy

- Passwords stored as scrypt hashes
- Role-based access for owner, manager, kitchen and waiter
- CSRF protection, a strict content security policy and login rate limits
- Uploaded pictures checked and renamed, and prices always worked out on the server

## How it's built

Python, Flask, SQLite and the Gemini API.

---

© 2026 Sacha. All rights reserved.
