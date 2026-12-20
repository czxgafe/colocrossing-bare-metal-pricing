# Cheap dedicated server ColoCrossing: how low the prices actually go, which configs ship without IPMI, and the 3.5% that isn't on the price list

ColoCrossing's cheapest regular dedicated server is the **Bronze at $34.95/mo**: Xeon E3-1240v3 (4C/8T), 16 GB RAM, 1 TB SSD, 40 TB of transfer on a 1 Gbps port. The lowest price the company has published in the past two months is **$25/mo** for a 32 GB E3-1240v3 in Los Angeles and Buffalo, released as a stock-limited offer. Which of those two numbers applies to you depends on inventory, location and how you pay, and all three are covered below along with the 27-plan catalog, the promo codes, the three configs that arrive without IPMI, and the contract terms that decide what happens when the box goes down.

> **Quick pick**
> - Default buy: Bronze, **$34.95/mo**. The catalog also lists a 32 GB E3-1240v3 at the same price, so check which one the order page shows.
> - Need 10 Gbps and 128 GB: dual Xeon E5-2683v4, **$129.95/mo**.
> - Running one small site: the $3.95/mo VPS (1 vCPU, 1 GB, 25 GB SSD, 20 TB) is cheaper than any dedicated box here.
> - 👉 [Check the current dedicated server offers](https://cloud.colocrossing.com/aff.php?aff=2350)

## What $34.95 buys, and why a $25 version of the same CPU exists

The Bronze configuration is an E3-1240v3 running at 3.4 GHz with a 3.8 GHz turbo, 16 GB of RAM, a 1 TB SSD and 40 TB of monthly transfer on a 1 Gbps port with a /30 IPv4 block. It's Haswell-era hardware, four cores and eight threads, and it is the floor of the regular price list.

The third-party catalog that tracks this lineup lists a second plan called Silver: the same E3-1240v3, same 1 TB SSD, same 40 TB, but **32 GB of RAM for the same $34.95**. If both show up when you order, the 32 GB one is the obvious pick and the 16 GB version exists mainly to make the $34.95 entry price look lower than it is.

Then there's the promotional version. In a post dated 2026-11-06, ColoCrossing listed a **32 GB E3-1240v3 with 1 TB SSD and 40 TB for $25.00/mo**, available in Los Angeles and Buffalo, "available while inventory lasts". That's $9.95 below the catalog price for more RAM. The catch is exactly what the wording says: two locations out of ten, and it disappears when the stock does. A later Black Friday post from 2026-11-25 put the same $25 plan in Buffalo only and added a $20/mo E3-1240v2 above it. Those sale pages regularly show the cheapest tiers sold out, so treat $25 as a price that appears and vanishes rather than a standing offer.

## Every plan in the ColoCrossing bare-metal catalog

All configurations below carry **40 TB of transfer**; the port is either 1 Gbps or 10 Gbps and is listed per row. Prices are base configurations and exclude upgrades and setup fees. The catalog lists 28 entries; one Ryzen 9 9950X configuration appears twice at the same price, so 27 distinct builds are shown.

| Configuration | RAM | Storage | Port | Price/mo | Order |
| --- | --- | --- | --- | --- | --- |
| Bronze Xeon E3-1240v3 4C/8T | 16 GB | 1 TB SSD | 1 Gbps | $34.95 | [ Check price](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Silver Xeon E3-1240v3 4C/8T | 32 GB | 1 TB SSD | 1 Gbps | $34.95 | [ Check price](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Silver Plus Xeon E3-1270v6 4C/8T | 32 GB | 1 TB SSD | 1 Gbps | $59.95 | [ Check price](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Silver Plus Xeon E3-1270v6 4C/8T | 64 GB | 1 TB SSD | 1 Gbps | $79.95 | [ Check price](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Dual Xeon E5-2683v4 32C/64T | 128 GB | 1 TB SSD | 10 Gbps | $129.95 | [ Check 10 Gbps build](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Gold 2× Xeon E5-2660v2 20C/40T | 32 GB | 1 TB SSD | 1 Gbps | $139.95 | [ Check price](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Dual Xeon E5-2683v4 32C/64T | 256 GB | 1 TB SSD | 10 Gbps | $149.95 | [ Check price](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Gold Plus 2× Xeon E5-2697v2 32C/48T | 128 GB | 1 TB SSD | 1 Gbps | $159.95 | [ Check price](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Dual Xeon E5-2699v4 44C/88T | 128 GB | 1 TB SSD | 10 Gbps | $169.95 | [ Check price](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Ryzen 9 3900X 12C/24T | 128 GB | 1 TB NVMe | 1 Gbps | $179.00 | [ Check price](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Ryzen 9 7950X 16C/32T | 128 GB | 2×1.92 TB NVMe | 10 Gbps | $179.00 | [ Check price](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 2× Xeon E5-2683v4 32C/64T | 256 GB | 1 TB SSD | 10 Gbps | $189.95 | [ Check price](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Dual Xeon E5-2699v4 44C/88T | 256 GB | 1 TB SSD | 10 Gbps | $189.95 | [ Check price](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 2× Xeon Gold 6152 44C/88T | 256 GB | 2×1.92 TB NVMe | 10 Gbps | $199.95 | [ Check price](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Ryzen 9 5950X 16C/32T | 128 GB | 1 TB NVMe | 1 Gbps | $209.00 | [ Check price](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 2× Xeon E5-2699v4 44C/88T | 128 GB | 1 TB SSD | 10 Gbps | $229.95 | [ Check price](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 2× Xeon Platinum 8180 56C/112T | 256 GB | 2×1.92 TB NVMe | 10 Gbps | $249.95 | [ Check price](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Ryzen 9 7950X 16C/32T | 192 GB | 1×1.92 TB NVMe | 10 Gbps | $259.00 | [ Check price](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 2× Xeon Gold 6252 48C/96T | 256 GB | 2×1.92 TB NVMe | 10 Gbps | $369.00 | [ Check price](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 2× Xeon Platinum 8280 56C/112T | 256 GB | 2×1.92 TB NVMe | 10 Gbps | $399.00 | [ Check price](https://cloud.colocrossing.com/aff.php?aff=2350) |
| EPYC Rome 7402P 24C/48T | 256 GB | 2×1.92 TB NVMe | 10 Gbps | $479.00 | [ Check price](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Ryzen 9 7950X 16C/32T | 128 GB | 1.92 TB NVMe | 10 Gbps | $525.00 | [ Check price](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 2× EPYC 7551 64C/128T | 128 GB | 2×1.92 TB NVMe | 10 Gbps | $550.00 | [ Check price](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Ryzen 9 7950X 16C/32T | 192 GB | 1.92 TB NVMe | 10 Gbps | $570.00 | [ Check price](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Ryzen 9 9950X 16C/32T | 192 GB | 1.92 TB NVMe | 10 Gbps | $585.00 | [ Check price](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 2× EPYC 7551 64C/128T | 256 GB | 2×1.92 TB NVMe | 10 Gbps | $750.00 | [ Check price](https://cloud.colocrossing.com/aff.php?aff=2350) |
| EPYC Milan 7C13 64C/128T | 256 GB | 2×1.92 TB NVMe | 10 Gbps | $875.00 | [ Check price](https://cloud.colocrossing.com/aff.php?aff=2350) |

*Catalog checked 2026-12-17. Prices and stock are subject to the order page.*

The pattern is straightforward: below $130 you get DDR3/DDR4 Xeon E3 or older E5 silicon on 1 Gbps, from $129.95 up you get 10 Gbps and core counts in the 32C/64T range, and everything above roughly $250 is modern NVMe territory. The cheapest 10 Gbps entry is the $129.95 dual E5-2683v4 with 128 GB, which is also the build most people looking for bandwidth should price first.

### The cloud metal side, which is cheaper than the dedicated floor

Three fixed configurations sit on 10 Gbps host nodes in Buffalo, all with 20 TB of transfer, a 1 Gbps port and one IPv4:

| RAM | Storage | CPU | Transfer | Price/mo | Order |
| --- | --- | --- | --- | --- | --- |
| 8 GB | 120 GB SSD | 4 CPU | 20 TB | $20.00 | [ Check cloud metal](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 16 GB | 250 GB SSD | 8 CPU | 20 TB | $38.00 | [ Check cloud metal](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 32 GB | 500 GB SSD | 8 CPU | 20 TB | $78.00 | [ Check cloud metal](https://cloud.colocrossing.com/aff.php?aff=2350) |

The $20 tier undercuts the $34.95 dedicated server on price while offering half the transfer and no stated IPMI or hardware customisation. The product page describes dedicated CPU allocation, full root access, instant deployment and a 100% uptime SLA, but nothing that explains how resource isolation compares with a bare-metal box. Treat these as a separate product line and pick between them on the things that are documented: transfer allowance, storage, and whether you need hardware-level access.

VPS is the third option and the cheapest entry to the brand at **$3.95/mo** for 1 vCPU, 1 GB RAM, 25 GB SSD and 20 TB on a 1 Gbps port, billed monthly with no introductory discount and no setup fee. Twelve months of the Starter plan comes to $47.40. Larger VPS tiers have been marked out of stock, and the November promo post said the company was still restocking VPS inventory.

## The promo tiers and the three codes

These are the offer configurations from the official 2026-11-06 post, all with 40 TB of transfer, a 1 Gbps port and a /30 IPv4 block:

| Configuration | RAM / Storage | Location | Price/mo | Code |
| --- | --- | --- | --- | --- |
| Xeon E3-1240v3 | 32 GB DDR3 / 1 TB SSD | Los Angeles, Buffalo | $25.00 | none |
| Xeon E3-1270v3 | 32 GB DDR3 / 1 TB SSD | Buffalo | $29.00 | none |
| Xeon E3-1230v5 | 16 GB DDR4 / 1 TB NVMe | Los Angeles | $35.00 | FLASHLAE3 for $29 (first 20 orders) |
| 2× Xeon E5-2699v4 | 128 GB DDR4 / 1 TB SSD | Buffalo | $79.00 | none |
| i9-11900K, no IPMI | 64 GB DDR4 / 1 TB NVMe | Buffalo | $79.00 | SUMMER20OFF for $59 (first 10) |
| Ryzen 9 7950X, no IPMI | 32 GB DDR5 / 1 TB NVMe | Buffalo | $79.00 | none |
| i9-14900K, no IPMI | 64 GB DDR4 / 1 TB NVMe | Buffalo | $99.00 | FLASH20OFF for $79 (first 10) |
| 2× Xeon Gold 6152 | 128 GB DDR4 / 1 TB SSD | Los Angeles | $99.00 | none |

The post states plainly that coupons are valid on new sales only and cannot be applied to existing services, and that the pricing is "available while inventory lasts". That post is six weeks old as of writing, so the codes and the stock behind them may have moved. Use the listed price as the reference point and treat any discount as a bonus if the order form still applies it.

Worth noting against the catalog: the $79.95 Silver Plus (E3-1270v6, 64 GB) and the $79 promo Ryzen 9 7950X (32 GB DDR5, 1 TB NVMe) cost the same. The Ryzen is a current-generation platform with NVMe; the Xeon is a four-core Skylake-era chip with twice the RAM. If the promo is live, the RAM is the only thing the Silver Plus wins on.

## Three of the cheap fast boxes have no IPMI

The i9-11900K, Ryzen 9 7950X and i9-14900K offers are flagged **"No IPMI available"** in the official post. The catalog rows for those same CPU families don't repeat the warning, so it's easy to order one expecting remote console access and find out afterwards.

What that means in practice: no out-of-band console, no remote power cycling or virtual media from a browser. Recovery depends on SSH access, the OS reinstall tools in the customer portal, and remote hands. If your plan for a broken bootloader is "open a KVM and fix grub", those three configurations don't support it. If you run configuration management and can rebuild a node from scratch, it matters much less. The regular Xeon and EPYC builds are advertised with full IPMI access, remote reboots and OS reinstalls.

## What the monthly price doesn't include

**The 3.5% card and PayPal surcharge.** The master services agreement on the customer portal adds a 3.5% service charge to credit card and PayPal payments, and lists pre-authorized credit card, PayPal, ACH, wire transfer and check as accepted methods. At the entry price that turns **$34.95 into about $36.17 a month**, or roughly $434 across twelve months instead of $419.40. The same math on the $25 promo is $25.88. Twelve months of the $59.95 Silver Plus comes to $719.40 before the surcharge. The colocation FAQ page lists four payment methods without mentioning the fee at all, and nothing on the product pages says whether it applies to self-serve VPS or dedicated orders, so check the first invoice rather than assuming.

**Management, backups and DDoS mitigation.** All three are listed as paid add-ons with no public pricing. The home page FAQ says most data center packages include DDoS protection, while the product pages list mitigation as an add-on; until someone confirms in writing which applies to a dedicated server, budget for it as a paid extra.

**Support beyond the basics.** An older terms of service document still on the site prices support work at $125 an hour in 15-minute increments and doesn't say which requests count as billable.

There's no control panel included either. These are unmanaged boxes, and the web stack is yours to install.

## The SLA exists in three versions, and they disagree

Marketing pages repeat "100% network uptime SLA" on the VPS, dedicated and data center pages. The master services agreement promises 100% uninterrupted transit to the Internet, but names **"all colocation Customers"** specifically: one day of prorated fees per hour of downtime, capped at 50% of that month's bill, with up to 20 minutes of scheduled maintenance and causes outside the company's control excluded. An older terms of service document says the company "makes no guarantees of service of any kind" and contains no credit schedule.

So the 100% claim is printed, the remedy is capped at half a month, and the document that contains the remedy doesn't obviously cover a dedicated server rental. Before paying, ask sales in writing which agreement governs your order and whether the credit schedule applies to it. That answer is worth more than the marketing line.

The same paperwork problem shows up in the entity name. The portal's master services agreement is issued by "HostPapa, Inc., doing business as ColoCrossing" under Ontario law, an older ToS names "ColoCrossing, a division of Velocity Servers Inc.", and the site footer carries a Managed.com logo without explanation. Check the agreement shown at checkout to see who you're actually contracting with.

## Cancellation, refunds and the timing rules

There is **no money-back guarantee** on any product page. The older terms say unused fees "may be returned" pro rata after cancellation, which is permission, not a promise.

Cancellations go through the online billing centre. A request submitted less than six days before the invoice due date rolls to the next billing date, so a cancellation you file on the 28th of the month can still generate another invoice. Contract customers on the MSA renew automatically and need **60 days' written notice** before the renewal date. If you're testing a $25 box for a month, use monthly billing and cancel early in the cycle.

Third-party reputation is mixed: Trustpilot sits at **2.7**. The same review database credits the lineup with generous transfer (20 TB per VPS, 40 TB per dedicated server), flat pricing with no expiring intro rate, and Windows availability, and lists the old entry-level CPUs, the missing refund window and the inconsistent legal documents as the drawbacks.

## Where the servers actually are

The company advertises 10 locations: Buffalo, New York City, Chicago, Dallas, Los Angeles, Atlanta, Seattle, San Jose, Toronto and Dublin. Two of those names are looser than they look. The "New York City" facility has a Piscataway, New Jersey address, and the San Jose facility is in Santa Clara. One section of the data center page also says "8 Tier 3 Nationwide Datacenters", and the quote form offers Ashburn and Amsterdam, which aren't on the facility list. Facilities are described as SSAE 18 certified and staffed 24/7.

Dublin is the only European option, which makes it the relevant choice for EU latency. VPS is sold in just six of the ten cities: Buffalo, Los Angeles, Chicago, Dallas, Toronto and Dublin.

## Who should skip this

- **Anyone who wants a refund window.** None is stated.
- **Anyone who needs managed hosting.** Management, backups and DDoS protection are paid add-ons with no published price.
- **Anyone who needs a current-generation CPU on a small budget.** The sub-$80 tier is E3 v3 and v6 hardware.
- **Anyone who needs the paperwork to be clean.** Three documents name different companies and describe different SLA terms.

For context, here is what the alternatives in the same bracket cost according to the same review database, which is third-party data and may be out of date: RackNerd lists annual-billed KVM VPS from $1.83/mo and dedicated servers from $139/mo with a Trustpilot score of 4.3; ServerHub starts Xeon dedicated servers at $48 with IPMI and 20 TB of bandwidth; Database Mart starts dedicated servers at $27/mo and VPS at $2.52/mo, with a Trustpilot score of 4.4. ColoCrossing's advantage over those is the 40 TB per dedicated server and ten locations; its disadvantage is the contract trail.

## How to choose

- **One low-traffic site, lowest possible spend:** the $3.95/mo VPS. A dedicated server at $34.95 is overkill for a single site.
- **One busy site or a handful of containers:** Bronze at $34.95, or the 32 GB version if the order page still offers it at the same price.
- **Anything that needs 10 Gbps:** start at the dual E5-2683v4, $129.95.
- **You want a fast desktop-class CPU and can live without a console:** the $79 Ryzen 9 7950X promo, if it's in stock.
- **You need a specific city:** confirm the facility before ordering, especially for New York and San Jose, where the addresses are in New Jersey and Santa Clara.

Two things to settle before you pay. Ask sales, in writing, which SLA document applies to a dedicated server and whether the 50%-capped credit schedule covers it. Then confirm whether the 3.5% card or PayPal charge applies to your order, because it changes the real monthly cost of every plan on this page.

👉 [Compare the current ColoCrossing dedicated server lineup](https://cloud.colocrossing.com/aff.php?aff=2350)
