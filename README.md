# Cheap VPS: What $2–$11 a Month Buys, Which Plan Fits a VPN or WordPress, and the Renewal Trap to Check First (Full BageVM Plan Table)

A working VPS still starts at $1.99 a month. BageVM's Los Angeles TINY plan gives you 1 vCPU, 1GB of RAM, 10GB of SSD storage and 1TB of transfer at that price, billed monthly, and $10.99 buys the 4 vCPU / 8GB LARGE plan in the same location. That sits inside the wider budget market, where under $5 generally means 1 to 4GB of RAM and one or two vCPUs on shared cores: enough for a personal VPN, a small site, a bot or a Linux sandbox.

What follows is every plan BageVM publishes, the per-gigabyte math that shows which tier is priced well, the renewal multiples that turn a $3.49 plan into an $8.99 one at some competitors, and two default server settings at BageVM that decide whether it fits your project at all.

## Quick answer: which BageVM plan to buy

> **Most readers:** BageVM Los Angeles **MEDIUM at $5.99/month** — 2 vCPU, 4GB RAM, 30GB SSD, 5TB transfer. It costs $2 more than STARTER and doubles the RAM, which is the level where a WordPress site with real traffic, a Docker stack or n8n stops swapping to disk.
>
> **Minimal jobs:** Los Angeles **TINY at $1.99/month** — 1 vCPU, 1GB RAM, 10GB SSD, 1TB transfer. Enough for WireGuard, a Telegram bot, a jump box or learning Linux. The extra $4 for STARTER buys capacity you won't use if the box only runs a tunnel.

👉 [Get the Los Angeles MEDIUM plan at $5.99/month](https://www.bagevm.com/aff.php?aff=71)

The TINY-to-STARTER jump is the one upgrade worth thinking about: $2 buys a second vCPU, a second gigabyte of RAM, 10GB more disk and 1TB more transfer. STARTER-to-MEDIUM is $2 for the same kind of step up in RAM, disk and transfer. BageVM prices its low end aggressively enough that skipping two tiers rarely saves much.

## Every BageVM plan and price

BageVM runs the same four tiers in two locations, Los Angeles and Hong Kong, priced monthly in USD. Both columns below come from the official pricing page.

| Plan | vCPU / RAM | Storage | Los Angeles | Hong Kong | Order |
| --- | --- | --- | --- | --- | --- |
| TINY | 1 vCPU / 1GB | 10GB SSD | $1.99/mo | $2.99/mo | [Order TINY](https://www.bagevm.com/aff.php?aff=71) |
| STARTER | 2 vCPU / 2GB | 20GB SSD | $3.99/mo | $5.99/mo | [Order STARTER](https://www.bagevm.com/aff.php?aff=71) |
| MEDIUM | 2 vCPU / 4GB | 30GB SSD | $5.99/mo | $8.99/mo | [Order MEDIUM](https://www.bagevm.com/aff.php?aff=71) |
| LARGE | 4 vCPU / 8GB | 50GB SSD | $10.99/mo | $15.99/mo | [Order LARGE](https://www.bagevm.com/aff.php?aff=71) |

Monthly transfer scales with the tier: 1TB, 2TB, 5TB and 10TB.

Two things the table makes obvious. Hong Kong costs exactly $1 to $5 more per month than Los Angeles for identical specs, so pay the premium only if your users or your own latency tests point at Asia. And the per-gigabyte price of RAM falls as you climb: $1.99/GB on Los Angeles TINY, $2.00 on STARTER, $1.50 on MEDIUM, $1.37 on LARGE. Hong Kong runs $2.99, $3.00, $2.25 and $2.00 on the same scale. The 8GB LARGE plan is the cheapest memory per dollar in the lineup, but only if you'll fill 8GB.

### The Salt Lake City group is a different set of plans

BageVM's store also lists a separate Salt Lake City group with its own specs and prices, so don't assume the tier names match the table above:

| Plan | vCPU / RAM | Storage | Transfer | Price |
| --- | --- | --- | --- | --- |
| Salt Lake City TINY | 1 vCPU / 1GB | 20GB SSD | 4TB @ 1Gbps | $2.99/mo |
| Salt Lake City STARTER | 1 vCPU / 2GB | 30GB SSD | 8TB @ 2Gbps | $4.99/mo |
| Salt Lake City MEDIUM | 2 vCPU / 2GB | 40GB SSD | 12TB @ 2Gbps | $8.99/mo |
| Salt Lake City LARGE | 3 vCPU / 4GB | 50GB SSD | 20TB @ 3Gbps | $14.99/mo |

Compare the two STARTER plans: Los Angeles gives you 2 vCPU, 20GB of disk and 2TB of transfer for $3.99; Salt Lake City gives you 1 vCPU, 30GB of disk and 8TB of transfer for $4.99. Pick Los Angeles when you need CPU, Salt Lake City when you need disk and bandwidth.

### What comes with the server

- **IPs and access:** 1 IPv4 and 1 IPv6 address per plan.
- **Hardware listed on the Salt Lake City store group:** AMD 9950X CPUs, DDR5 memory, NVMe storage.
- **Network:** transit over Cogent, GTT, HE, Lumen and PCCWG, with "No China Mainland Optimization Guaranteed" stated on the listing. If you need China-optimized routing, this is not the provider for it, and the listing says so plainly.
- **DNS unlocking:** Netflix, Disney+, YouTube Premium and ChatGPT are listed as unlocked on that same store page.
- **Ports:** the Salt Lake City listings carry "Default Block 22 out Port" and "Block 25 Port". Read literally, outbound SSH and outbound SMTP are closed by default. That rules out running a mail server, and it means anything on the box that pushes over SSH port 22 needs a workaround or a support ticket. Confirm with support before ordering if either matters.
- **Refunds:** the Salt Lake City TINY listing states "No refunds". Treat the refund policy as plan-specific and check the terms for the exact plan and location you're buying.

## The sticker price is not the bill

A cheap VPS quote covers the bare server. Everything your project actually needs may sit outside it. Check each of these before you commit:

1. Control panel fees (cPanel, Plesk and DirectAdmin are commonly billed separately)
2. Backup and snapshot charges
3. Extra IPv4 addresses
4. Renewal price increases after the first term
5. Managed support, if the plan is unmanaged
6. Migration fees to move data in or out
7. Security add-ons such as malware scanning, firewalls or DDoS protection
8. Bandwidth overage or fair-use throttling
9. Advanced monitoring

Renewal is where the damage usually happens. Among budget providers tracked in November 2026, A2 Hosting's Self Managed 2GB plan is $3.49/month on a three-year term and renews at **$8.99/month, 2.6 times the headline**. Hostinger's KVM 1 goes from $5.19 to **$11.99 (2.3×)**, AccuWebHosting's VPS Edge from $4.84 to **$9.77 (2.0×)**, GreenGeeks' 4GB from $9.99 to **$19.99 (2.0×)**. RackNerd, Namecheap and Raff Technologies hold the same price at renewal. The difference between those two groups, over three years, dwarfs the difference between a $1.99 plan and a $3.99 one.

BageVM's pricing page shows monthly rates and does not publish a separate renewal price. Ask support what your plan renews at before you buy, and keep the answer. 👉 [Check BageVM's current plan list and monthly rates](https://www.bagevm.com/aff.php?aff=71)

One more line item nobody advertises: cheap plans share CPU cores more heavily and come with thinner support than mid-range ones. Keep your own backups whatever you pay.

## Which tier fits your workload

Match the plan to the job, not to the biggest number on the page.

- **1GB RAM (TINY):** WireGuard or OpenVPN for a handful of devices, a monitoring bot, a scheduled script runner, a place to practice Linux. A single low-traffic static site also fits.
- **2GB RAM (STARTER):** the entry point for a small WordPress install with a database and a control panel running alongside it.
- **4GB RAM (MEDIUM):** WordPress with actual traffic, a Docker stack, n8n, a small game server, or several small sites on one box.
- **8GB RAM (LARGE):** multiple sites, heavier databases, or workloads where you'd rather over-provision than debug memory pressure at 2am.

For scale, a 1–2GB VPS handles roughly 5–10 lightweight sites, a 4–8GB box handles 20–50, and 8GB+ with multiple cores supports 50 or more, provided the stack is tuned. Those numbers assume static or lightly dynamic sites; WooCommerce, a database-heavy app or several concurrent PHP workers will hit the ceiling much sooner, and the symptom is not a clean error but a server that gets slower every week.

If your site is already past roughly 90,000 monthly visits, or you need root access, custom PHP modules or a disposable test environment, a VPS is the right shape of product. If none of that applies, a $1.99 plan is $24 a year spent on capacity you won't touch.

👉 [Start with the $1.99 TINY plan if a tunnel or a bot is all you need](https://www.bagevm.com/aff.php?aff=71)

## How BageVM's entry prices compare with the rest of the budget market

Third-party price tracking from 13 November 2026, listed for reference only. Terms and renewal behaviour vary enormously, which is the point of the table.

| Provider and plan | RAM / vCPU | Price | Term | Renewal |
| --- | --- | --- | --- | --- |
| RackNerd 1GB KVM | 1GB / 1 | $1.83/mo | 1 year, $21.96 upfront | same price |
| InterServer 1 Slice | 2GB / 1 | $3.00/mo | monthly | not published |
| IONOS VPS S+ | 2GB / 1 | $5.00/mo | 1 year, $60 upfront | $6.00/mo |
| Hostinger KVM 1 | 4GB / 1 | $5.19/mo | 2 years, $124.56 upfront | $11.99/mo (2.3×) |
| Contabo Cloud VPS 4 | 8GB / 4 | $5.28/mo | 2 years, $126.72 upfront | $6.60/mo |
| A2 Hosting Self Managed 2GB | 2GB / 1 | $3.49/mo | 3 years, $125.64 upfront | $8.99/mo (2.6×) |

RackNerd's $1.83 is lower than BageVM's $1.99, and it requires paying $21.96 up front for a year to get it. BageVM's rates are monthly with no prepayment. If you might cancel in three months, that difference matters more than sixteen cents.

## When a cheap VPS is the wrong purchase

Skip VPS hosting entirely if you're still learning FTP, WordPress and cPanel, if you can't absorb the monthly cost without strain, if you don't want to manage a server yourself, or if the site you're moving is non-critical and low-traffic. Shared hosting or a managed plan costs more per month and removes the parts you'd otherwise be learning during an outage.

The same logic applies one level up: a $5.99 unmanaged plan where you patch the OS, configure the firewall and restore your own backups is not cheaper than a managed plan at twice the price if you value the hours.

## Four checks before you pay

1. **Reputation:** several years in business, consistent reviews, clear policies, prices that look plausible rather than miraculous.
2. **Infrastructure transparency:** data centre locations, CPU model, SSD or NVMe, virtualisation type, bandwidth rules and how resources are allocated. BageVM names its CPU, transit providers and port speeds, which is more than many budget hosts disclose.
3. **Payment and refund terms:** money-back window, renewal pricing, accepted payment methods. BageVM's Salt Lake City TINY listing says no refunds, so read the terms for your specific plan.
4. **First-week testing:** watch uptime, response time and disk performance for the first seven days. That's when a mismatch between the promise and the box shows up.

## FAQ

**Will the price go up at renewal?**
BageVM's pricing page doesn't publish renewal rates. Ask before ordering. At other budget hosts the first-term price is often 2× to 2.6× below renewal.

**Is $5 a month enough for a real site?**
For a small WordPress site or a handful of light sites, yes. Under $5 typically gets 1–4GB of RAM and 1–2 shared vCPUs, which is the right size for a VPN, a bot, a small site or a learning environment.

**Can I get a refund?**
Policies differ by plan and location. BageVM's Salt Lake City TINY listing states "No refunds"; other providers range from 30-day money-back guarantees to three-day windows to no refunds at all. Confirm before you pay.

**Do I need my own backups?**
Yes, at any price. Backup and snapshot features are frequently paid add-ons, and provider-side backups are not a substitute for a copy you control.

**Monthly or annual?**
Monthly costs more per month and keeps you free. Annual locks in a lower rate and exposes you to renewal pricing and to the provider's future. On a $1.99 plan, the annual saving is small enough that monthly is usually the better trade.

## Pick by workload, then confirm two numbers

A tunnel, a bot or a Linux sandbox: Los Angeles TINY at $1.99/month. A small WordPress site: STARTER at $3.99. WordPress with traffic, Docker, n8n or several sites: MEDIUM at $5.99, which is the plan most people should default to. Needing disk and bandwidth more than cores: the Salt Lake City STARTER at $4.99. Serving Asia: Hong Kong, at the location premium.

Before you pay, confirm two numbers: what your plan renews at, and what the refund window is for that exact plan and location.

👉 [See BageVM's full plan list and current monthly prices](https://www.bagevm.com/aff.php?aff=71)
