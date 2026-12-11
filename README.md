<div align="center">

# Mohab Hatem

**Software engineer · Alexandria, Egypt**

I build systems end to end: Windows desktop apps in C# and WPF, web apps on ASP.NET Core MVC with SQL Server, and Python when the problem needs machine learning.

[![Mostaql](https://img.shields.io/badge/Mostaql-mohabhatem-2E8B57?style=flat-square)](https://mostaql.com/u/mohabhatem)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-mohabhatem-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mohabhatem)
[![Available for freelance](https://img.shields.io/badge/available_for_freelance-yes-1F6FEB?style=flat-square)](https://mostaql.com/u/mohabhatem)

</div>

---

## What I build

| | |
|---|---|
| **Desktop** | WPF applications with real business logic: inventory, sales, invoicing, printing. |
| **Web** | ASP.NET Core MVC with SQL Server, from interface and database design to hosting, domain and HTTPS. |
| **Hardware** | Sensor acquisition, signal processing, and the indicators that make the readings useful. |
| **Data & ML** | Python, deep learning, NLP, computer vision. |

## Selected work

### Clothing Store POS & Inventory
A clothing shop sells the same item in several sizes and colours, and that is where general POS software falls short: stock has to be counted per variant, not per product.

This desktop application tracks every product by size and colour, keeps live stock as sales come in, prints barcodes and labels for new items, and issues invoices on a thermal printer. It also keeps supplier and customer records, and reports on sales and profit.

Built with C# and WPF on SQL Server. The shop installs it once, and the app updates itself from GitHub Releases, so new versions arrive without anyone visiting the shop.

`C#` `WPF` `SQL Server`

[View project](https://mohab-hatem.vercel.app/projects/clothing-store-pos)

### Café POS and Management System
A café's day depends on two things: speed at the counter, and clarity at closing. Orders are taken while a queue is waiting, orders stay open until the customer leaves, and at the end of the night the owner needs to know what was sold and what was actually earned. Paper tickets and spreadsheets make that slow and easy to get wrong.

This is a Windows desktop system that runs the counter and the back office in one place. Staff add products with their prices, issue invoices, and keep an order open until the customer pays, then close it. At the end of the day the system produces a closing summary, and at any time the owner can pull monthly and profit reports showing what moved and what it made.

Built in C# with WPF on SQL Server, with products, orders and sales held in a relational database rather than a local file.

It runs on the same foundation as the retail POS I built for a clothing store: one structure for products, invoices and reporting, adapted to how the business actually sells.

`C#` `WPF` `SQL Server`

[View project](https://mohab-hatem.vercel.app/projects/cafe-pos)

### Fada Silver — Bilingual Jewellery Store
Fada needed a store that sells silver jewellery in Egypt and speaks to customers in both English and Arabic. Arabic here means more than translated labels: the layout has to read right to left, and prices, product details and checkout have to work in both directions.

The store runs on ASP.NET Core MVC with SQL Server: a catalogue with collections and product pages, cart and checkout, online payment, and prices in EGP. Content and interface are managed in both languages, with the Arabic written as Arabic rather than translated from the English.

`ASP.NET Core MVC` `SQL Server`

[View project](https://mohab-hatem.vercel.app/projects/fada-silver) · [Live site](https://fada-silver.com/)

### Silver Shop Management System
A silver shop does not price its stock like a normal retailer. A piece is worth its weight in a given purity plus a making charge, and the shop needs to know how many grams it is holding per category, not just how many pieces.

Blue Silver is an admin panel for one shop that handles exactly that. The catalogue is priced by silver purity, weight and making charge, and stock is counted in grams per category. It records direct sales, buys and sells scrap with its own stock, tracks expenses, keeps suppliers and their debts, and maintains a silver-inventory ledger. Profit-and-loss reports close the loop.

The panel is Arabic-first with a full English version and correct RTL, built with ASP.NET Core and SQL Server.

`ASP.NET Core` `SQL Server`

[View project](https://mohab-hatem.vercel.app/projects/silver-shop-system) · [Live site](https://silver.runasp.net/)

### Gold Shop Management System
Gold moves with the market every day, and a gold shop has to buy, sell and price against a rate that changes while the shop is open. Weight is in grams, value is in karats, and the same piece is worth something different tomorrow.

The system keeps the daily gold price for 18, 21, 22 and 24 karats and values everything from it: products by karat and weight, a POS that issues invoices, and scrap buying and selling. It also covers raw-gold inventory, the treasury, staff roles and permissions, and VAT and e-invoice settings.

Built with ASP.NET Core and SQL Server, with an Arabic and English interface.

`ASP.NET Core` `SQL Server`

[View project](https://mohab-hatem.vercel.app/projects/gold-shop-system) · [Live site](https://blue-gold.runasp.net/)

### NFC Memory Pages for Jewellery Pieces
A piece of jewellery carries a story, and a paper card gets lost. This product gives every piece a page of its own: a personal page built from the client's photos and words, opened by tapping the NFC tag inside the box with a phone.

Each page is built to order from the client's own data and photos, then deployed on Vercel with its own link. The page carries a cover, a gallery and the story behind the piece, in English and Arabic.

[View project](https://mohab-hatem.vercel.app/projects/nfc-memory-pages)

### CPII — Cognitive-Postural Dual-Task Assessment
Assessing balance while a patient is doing a mental task is hard to do by hand: two things have to be measured at once, at a rate no one can follow with a stopwatch, and turned into numbers that can be compared between sessions.

CPII is a desktop system that reads four load cells and two IMU sensors at 25 readings per second, processes the signals, and turns them into clinical indicators: centre of pressure, RMS, maximum angular velocity, dual-task cost and reaction time.

Built with C# and WPF.

`C#` `WPF` `sensors`

[View project](https://mohab-hatem.vercel.app/projects/cpii-dual-task-assessment)

## Toolbox

![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![WPF](https://img.shields.io/badge/WPF-512BD4?style=flat-square&logo=windows&logoColor=white)
![ASP.NET Core MVC](https://img.shields.io/badge/ASP.NET_Core_MVC-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
