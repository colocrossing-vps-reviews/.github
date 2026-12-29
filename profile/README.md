**Short answer: ColoCrossing is a legitimate Buffalo-based data center operator selling unusually cheap VPS with generous bandwidth — $3.95/month gets you 1 vCPU, 1 GB RAM, 25 GB SSD and 20 TB of transfer, and that price never goes up at renewal because there is no promo pricing to expire.** The catch is in the paperwork: no refunds on Cloud VPS under any circumstances, a 100% uptime claim backed by weak written credits, a Trustpilot score around 2.6, and no IPv6 by default. This review walks through every current plan, the real total cost, the terms most reviews skip, and the situations where you should buy elsewhere.

<img width="2969" height="1178" alt="image" src="https://github.com/user-attachments/assets/177b243b-72ce-4da8-ad48-833b895995c6" />

## Quick verdict

If you want a cheap, unmanaged VPS for traffic-heavy workloads — proxies, bots, backups, staging, a personal VPN — the **Starter plan at $3.95/month with 20 TB of traffic** is one of the better deals among hosts that actually own their data centers. Pay monthly, not yearly, because nothing is refundable.

👉 [Check Starter plan pricing and current stock on ColoCrossing Cloud](https://cloud.colocrossing.com/aff.php?aff=1304)

If you need fast single-core performance, IPv6, hourly billing, or a money-back window, skip to the alternatives section — ColoCrossing will frustrate you.

## All current Cloud VPS plans

ColoCrossing runs six standard monthly plans on its own cloud store. Prices are flat list prices with free setup; what you see is what you keep paying. The two largest plans were listed as out of stock when the store was last checked.

| Plan | vCPU | RAM | SSD | Price/mo | Order |
| --- | --- | --- | --- | --- | --- |
| Starter (1GB) | 1 | 1 GB | 25 GB | **$3.95** | [Order Starter](https://cloud.colocrossing.com/aff.php?aff=1304) |
| Standard (2GB) | 2 | 2 GB | 50 GB | **$6.95** | [Order Standard](https://cloud.colocrossing.com/aff.php?aff=1304) |
| Premium (4GB) | 3 | 4 GB | 100 GB | **$13.95** | [Order Premium](https://cloud.colocrossing.com/aff.php?aff=1304) |
| Professional (8GB) | 4 | 8 GB | 165 GB | **$24.95** | [Order Professional](https://cloud.colocrossing.com/aff.php?aff=1304) |
| Enterprise (12GB) | 6 | 12 GB | 200 GB | $39.00 | [Check Enterprise availability](https://cloud.colocrossing.com/aff.php?aff=1304) |
| Enterprise+ (16GB) | 8 | 16 GB | 330 GB | $45.00 | [Check Enterprise+ availability](https://cloud.colocrossing.com/aff.php?aff=1304) |

Every plan includes 20 TB of monthly transfer on a 1 Gbps port and one IPv4 address. All run on KVM via the Virtualizor panel, with root access and a choice of AlmaLinux, CentOS, Debian, Ubuntu, Fedora, Rocky Linux, SUSE, or your own ISO.

One thing worth doing before you pick a tier: divide the price by RAM and you get roughly $2.81–$3.95 per GB across the lineup, with the 16 GB plan the cheapest per GB. But since Enterprise and Enterprise+ show "0 Available," the 8 GB Professional plan is currently the practical ceiling unless stock returns.

## Annual plans and the promo lines

Beyond the monthly table, ColoCrossing sells a separate annual lineup: **2 GB for $19.99/year and 12 GB for $88.99/year**, with 4 GB and 8 GB options in between, all including 20 TB of transfer and a 1 Gbps port. That 12 GB annual plan works out to about $7.42/month equivalent — less than a third of the 12 GB monthly price. There are also seasonal promo products, such as a holiday line with 40 TB of traffic starting at $10.99/year for 1 GB, which rotate depending on stock.

Two discount codes have recent verification history. **cny5824** takes roughly 58% off (you pay about 42% of list) and has no meaningful expiration; it was last confirmed working in November 2026. **LOWEND50** takes 50% off monthly VPS and is listed on ColoCrossing's own LowEndTalk/LowEndBox offers page. Codes are entered in the cart's discount field after you add a plan.

👉 [See all Cloud VPS plans and annual options on the official store](https://cloud.colocrossing.com/aff.php?aff=1304)

## The refund policy, stated plainly

ColoCrossing's own knowledge base says it directly: **"ColoCrossing does not offer refunds for Cloud VPS services."** That covers monthly and annual cycles, partial months, unused time, and plan changes. There is no trial, no money-back window, and no hourly billing — billing is monthly, quarterly, semi-annual, or annual.

This is the single most important fact in this review. It changes how you should buy:

- **Test with monthly billing first.** A yearly Starter costs $47.40; if the server disappoints in week two, that money is gone.
- The terms of service also state that support is *billable at $125.00 per hour in 15-minute increments* — unlikely to be enforced on routine tickets for a $3.95 server, but the right exists in the contract, and data-recovery attempts are explicitly billed at the sysadmin rate.
- The master services agreement allows fee increases of up to 3% per year with 30 days' notice and charges 1% monthly compounded on late invoices.
- The MSA names a **3.5% service charge on card and PayPal payments**. Whether that surcharge applies to self-service cloud store orders is not stated anywhere, so check your first invoice. Alipay is officially supported at cloud checkout per ColoCrossing's own blog, which is unusual for a US provider; cryptocurrency appears in some third-party writeups but not in the official payment documents.

## What the "100% uptime SLA" really means

Marketing pages promise a 100% network and uptime SLA. The written reality is messier. The master services agreement backs the promise for *colocation* customers with one day of prorated credit per hour of downtime, capped at 50% of the month's fee — with scheduled maintenance of up to 20 minutes a month excluded. The older terms of service, still published on the site, say ColoCrossing "makes no guarantees of service of any kind." Which document governs your VPS is not spelled out, and no credit schedule is published for cloud customers.

Practical translation: the network has been historically solid (ColoCrossing operates AS36352 with Tier 1 upstreams including Arelion, GTT, Cogent, and Hurricane Electric), but if uptime matters contractually, this SLA gives you little leverage.

## Real-world performance expectations

ColoCrossing's cheap plans run on lower-clock Xeon hardware. Third-party tests of the LA 4 GB tier recorded a Geekbench 6 single-core score around 277 — enough to run a system, light containers, and proxy workloads, but sluggish for compiling, transcoding, or database-heavy queries. The "1 Gbps port" is a port speed, not guaranteed bandwidth; independent iperf3 tests commonly measured 200–500 Mbps on shared hosts. For US East Coast access from China, third-party tests measured average latency around 232 ms on standard international routes — no CN2 optimization here.

Other limitations that only surface after purchase:

- **No IPv6 by default.** The pages list one IPv4 per VPS and say nothing about IPv6. If your project needs it, open a ticket before ordering.
- **IP changes cost about $3** each, per third-party reports.
- **Backups are a paid add-on** starting around $2/month; snapshots are available.
- **Windows Server 2016, 2019, 2022, and 2025** are selectable on every plan as *trial images at no charge* — but no license is sold, so continued Windows use requires you to supply your own license.

## Who ColoCrossing fits — and who should look elsewhere

**Good fit:** technical users who want maximum transfer per dollar (20 TB even on the $3.95 tier), need a US East Coast or budget Windows-capable box, are comfortable managing an unmanaged server, and read terms before paying. The company has operated its own Buffalo data center footprint since around 2006–2007 and is the upstream network behind many better-known budget brands, so the infrastructure underneath is more mature than the price suggests.

**Bad fit:** anyone who wants a refund window, guaranteed IOPS, IPv6, modern NVMe storage, hourly billing, or hand-holding support. Support is 24/7 by phone (800-518-9716) and portal, but the site's sales chat link was an empty placeholder when last checked, and the Trustpilot score sits around 2.6/5 from 112 reviews — low compared with most providers.

If those limitations matter to you, compare before buying: RackNerd offers annual KVM VPS from $1.83/month with a 4.3 Trustpilot rating, InterServer sells a 2 GB Linux VPS slice at $3/month with a 4.2 rating, and Database Mart has VPS from $2.88/month with a 4.4 rating. None of them matches ColoCrossing's 20 TB-per-plan traffic allocation at these prices, though.

## FAQ

**Does ColoCrossing have a free plan or trial?** No. Paid plans start at $3.95/month; annual plans start at $19.99/year.

**Is there hourly billing?** No. Billing cycles are monthly, quarterly, semi-annual, or annual.

**Where are the servers located?** VPS deploy in Buffalo, Chicago, Dallas, Los Angeles, Toronto, and Dublin. The company operates ten facilities total, including Atlanta, Seattle, San Jose, and New York City.

**Do prices go up at renewal?** The standard plans have no introductory discount, so the renewal price equals the sign-up price. The MSA does allow annual fee adjustments of up to 3% with notice.

**Can I upgrade later?** Yes. RAM, CPU, storage, and bandwidth can be scaled before and after purchase, and the panel supports custom ISOs.

## Bottom line

Here's the decision rule: if you mainly need cheap, high-transfer, root-access capacity and you're willing to manage everything yourself, start with **Starter at $3.95/month** — or jump to **Standard at $6.95** if 1 GB of RAM feels tight, since the jump doubles RAM, CPU, and storage for $3 more. Before you click buy, confirm two things: that the code **cny5824** still applies in your cart, and that your card or PayPal invoice doesn't include the 3.5% surcharge. And stick to monthly billing until the server has proven itself, because ColoCrossing will not give any of it back.

👉 [Order the Starter plan and test it for one month](https://cloud.colocrossing.com/aff.php?aff=1304)
