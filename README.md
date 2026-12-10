# BetoConquer · network of 3 MMORPG servers (since 2021)

**Live:** [betoluchenco.es/betoconquer](https://betoluchenco.es/betoconquer/) · **Portfolio:** [betoluchenco.es/home/en](https://betoluchenco.es/home/en/)

> 🔒 Source code is private. This repository is a case study.

A complete ecosystem of private Conquer Online servers running 24/7 since 2021. An MMORPG source in C# / .NET taken over as legacy code, thoroughly refactored and modernised, with three active variants (OP · Easy · Classic), a public website, payments, an admin panel and a purpose-built anti-cheat.

| | | |
|---|---|---|
| ![Servers](img/01.webp) | ![Portal](img/03.webp) | ![Player panel](img/08.webp) |
| Choosing between the three servers | Portal with live server status | Player panel |

## Highlights

- **C# / .NET backend** — legacy source refactored, modernised and maintained, with my own code in critical systems.
- **Custom anti-cheat** — real-time detection of hooks, external programs and modified memory.
- **Multi-payment gateway** — Binance Pay (USDT) + PayPal with webhooks, automatic delivery and refunds.
- **Accounts and sessions** — sign-up, recovery, verification and rate limiting against brute force; one account for all three servers.
- **Client autopatch** — automatic update pipeline: players always start on the latest build.
- **Admin panel + audit** — RBAC, account management, bans, events and traceable real-time logs.

## Stack

C# · .NET Framework · MySQL/MariaDB · PHP 8 · Apache · Windows Server · Binance Pay · PayPal API · Discord API · Cloudflare

<details>
<summary><strong>🇪🇸 Español</strong></summary>

Red de tres servidores privados de Conquer Online en funcionamiento 24/7 desde 2021. Código C# / .NET heredado, refactorizado y modernizado; web pública con registro y autoparche del cliente, pasarela de pago (Binance Pay + PayPal), panel de administración y anti-cheat propio.

El código es privado: este repositorio es la ficha del proyecto.
</details>

---
Built end to end by [Alberto](https://github.com/Betoluchenco) · [LinkedIn](https://www.linkedin.com/in/betoluchenco/)
