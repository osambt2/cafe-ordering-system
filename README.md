# Café Ordering System

A web app for cafés: guests order from their table, and staff run the floor from one live board.

> This repository presents the project. The source code is private.

![Staff board showing every table, its total and what it needs](images/01-table-board.webp)

## The problem

In a café, the order, the extra coffee, the call for help and the bill all wait for the same person to walk past the table.

## How it works

1. A guest scans the QR code on the table. The menu opens in Arabic or English.
2. Everyone at the table adds to the same cart from their own phone.
3. Staff accept all of the order, some of it, or none.
4. Guests can call for help or ask for the bill, and the table changes color on the board.
5. Staff split the payment by item, add a discount, and record cash or CliQ.

| Guest menu | Shared cart | Split payment |
|---|---|---|
| <img src="images/02-guest-menu.webp" width="240" alt="Guest menu in English"> | <img src="images/04-shared-cart.webp" width="240" alt="Shared cart with a note"> | <img src="images/07-split-payment.webp" width="240" alt="Paying for selected items"> |

![Sales report with demo data](images/09-sales-report.webp)

The sales numbers shown are demo data.

## Built with

| Part | Tools |
|---|---|
| Interface | React, Vite, Tailwind CSS |
| Server | C#, .NET 10 API, Entity Framework Core |
| Data | SQL database in Docker |

The server calculates prices and totals, never the phone.

## My role

Full-stack development: guest interface, staff interface, API and database.

## Rights

Copyright © 2026 Osama Abdel Latif. All rights reserved. The images and text here may not be reused without permission.
