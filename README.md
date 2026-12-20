# ColoCrossing Order VPS: Six Plans From $3.95/mo, the Five Regions Actually Offered, and What You Can't Undo After Paying

ColoCrossing sells six Cloud VPS plans between $3.95 and $45 a month, each with 20 TB of transfer, a 1 Gbps port and one IPv4 address. Checkout is a single WHMCS page and takes about two minutes to fill in. Two facts should shape how you fill it in: quarterly, semi-annual and annual terms carry no discount, and Cloud VPS payments are never refunded, monthly or annual. The plan and region you submit are the ones you keep.

Below is the full plan table, the order form field by field, what the optional extras add to the bill, and the limits that make this the wrong product for some workloads.

> **Quick pick:** the 1 GB at $3.95/mo handles one small site, a proxy or a bot; the 2 GB at $6.95/mo does the same job with room for a database and a build process. Running a control panel with several sites means the 4 GB at $13.95/mo plus a $23/mo cPanel Solo licence. The 12 GB and 16 GB plans exist for workloads that need that much RAM, and both showed 0 available in the store at the time of writing.
> 👉 [Check the six ColoCrossing Cloud VPS plans and current stock](https://cloud.colocrossing.com/aff.php?aff=2350)

## All six plans

| Plan | vCPU | RAM | SSD | Price | Order |
| --- | --- | --- | --- | --- | --- |
| 1 GB | 1 | 1 GB | 25 GB | $3.95/mo | [ Order the 1 GB plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 2 GB | 2 | 2 GB | 50 GB | $6.95/mo | [ Order the 2 GB plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 4 GB | 3 | 4 GB | 100 GB | $13.95/mo | [ Order the 4 GB plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 8 GB | 4 | 8 GB | 165 GB | $24.95/mo | [ Order the 8 GB plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 12 GB | 6 | 12 GB | 200 GB | $39.00/mo | [ Order the 12 GB plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 16 GB | 8 | 16 GB | 330 GB | $45.00/mo | [ Order the 16 GB plan](https://cloud.colocrossing.com/aff.php?aff=2350) |

Every plan ships with 20 TB of transfer, a 1 Gbps port, one IPv4 address and free setup. The store applies no discount for longer terms, so selecting annual billing doesn't lower the monthly rate.

## The order form, field by field

The configuration page is one long WHMCS form with six sections, in this order.

1. **Billing cycle.** Monthly, Quarterly, Semi-Annually, Annually. The three longer options cost the same per month as the first.
2. **Additional IPs.** A slider running from 0 to 50 that displays no price at all. A second IPv4 address costs a one-time $3, bought separately from the add-ons section of the store, which opens a ticket automatically.
3. **Region.** New York (USA), Los Angeles, Chicago, Dallas, Toronto. More on this below.
4. **Operating system.** AlmaLinux 9, Debian 12, Rocky Linux 9, Ubuntu 22.04 and 24.04, plus Windows Server 2016, 2019 and 2022, each labelled "Trial". No paid Windows licence is sold on the form, so you bring the key.
5. **Backups and cPanel.** Both optional, priced in the next section.
6. **Configure server.** Hostname, root password, NS1 and NS2 prefixes.

ColoCrossing's FAQ says servers are provisioned automatically with credentials delivered within minutes. The control panel is Virtualizor, and the VPS page mentions one-click apps and user ISO uploads, so a custom image should be possible if you'd rather build your own template.

## Regions: five at checkout, no Europe, and "New York" isn't a city

The marketing page lists six facilities, including Buffalo and Dublin. The order form lists five, and neither Buffalo nor Dublin appears by name, so a European location isn't on the menu at the moment. "New York, USA" is also unexplained: Buffalo sits in New York State, but the form never names the city. If latency to a specific coast decides the purchase, ask support which facility you'll land in before paying.

Each facility runs a Looking Glass with a test IP and sample files. Buffalo's test IP is 192.3.180.103. Pinging it and pulling a test file is the closest thing to a trial this product offers.

## Extras: backups, cPanel and a second IP

| Extra | Price | What you get |
| --- | --- | --- |
| Manual / snapshot backup | $2/mo | 3 backups a month, full copy, only the newest one retained |
| Daily backup | $10/mo | Incremental, 3-day retention, up to 5 restores a month |
| Weekly backup | $4/mo (the VPS page still shows $5) | Incremental, 2-day retention |
| cPanel Solo | $23/mo | 1 cPanel account |
| cPanel Admin / Pro / Plus / Premier | $27 / $42 / $55 / $64 per month | 1–5, 6–30, 31–50 and 51–100 accounts |
| Additional IPv4 | $3 one-time | Ordered from the store add-ons, ticket opens automatically |

The two backup prices that disagree come from different pages: the order form recorded $4/mo for weekly in a November 2026 check, while the VPS marketing page still prints $5. The cart is the number that counts.

cPanel is where a cheap VPS stops being cheap. Solo covers one account at $23/mo, but Admin covers up to five for $27/mo, so anyone planning two or more accounts should skip Solo entirely. Pair the 4 GB plan with Admin and you're at $40.95/mo, close to triple the bare server. If cPanel isn't mandatory for your stack, stay on the $13.95 plan and install a free panel.

👉 [Start an order and price the 4 GB plan with your choice of licence](https://cloud.colocrossing.com/aff.php?aff=2350)

## Monthly, annual, and the promo page

Annual billing on a standard plan is twelve times the monthly rate with nothing taken off: the 1 GB server costs $47.40 for a year whether you pay monthly or up front. Any real saving sits on a separate set of promotional plans sold as their own products in the store.

| Plan | Standard, 12 × monthly | Promo annual | SSD: standard vs promo |
| --- | --- | --- | --- |
| 1 GB | $47.40 | $17.99/yr | 25 GB vs 20 GB |
| 2 GB | $83.40 | $29.99/yr | 50 GB vs 40 GB |
| 4 GB | $167.40 | $49.99/yr | 100 GB vs 60 GB |
| 8 GB | $299.40 | $96.99/yr | 165 GB vs 80 GB |

Those four annual prices are what the Black Friday page currently lists; whether stock remains by the time you read this is only visible inside the store. The trade is disk space, and it gets steep near the top: the 8 GB promo ships 80 GB of SSD against 165 GB on the standard plan.

Two conditions come attached to any promotional plan. It cannot be moved to another region later, so the region chosen at checkout is permanent. And the offer page says nothing about renewal pricing, which matters more than usual here because no Cloud VPS payment is refundable.

👉 [Compare the promo and standard plans in the ColoCrossing store](https://cloud.colocrossing.com/aff.php?aff=2350)

## What the product doesn't do

- **IPv6.** Not offered on any plan.
- **An API.** There's no programmatic provisioning, so Terraform, scripted rebuilds or autoscaling have nothing to call.
- **Port 25.** Closed by default. A ticket explaining your sending purpose can get it opened, and approval is ColoCrossing's decision. Mailing lists and cold email belong on a different host.
- **Refunds.** Cloud VPS payments are not refunded, monthly or annual, including unused time. The only refund language covers a pro-rata return if ColoCrossing itself cancels the service.
- **Region changes on promo plans.** Not possible, at any price.
- **Region changes on standard plans.** Ticket only, subject to stock, with downtime and new IP addresses.
- **Support that can be billed.** The terms allow any support request to be charged at $125/hour in 15-minute increments. They don't say how strictly that's applied to routine tickets, so read the clause yourself before leaning on support for anything beyond a rebuild.
- **Cancellation cut-off.** A cancellation request that arrives fewer than six days before an invoice due date takes effect from the following billing date, so that invoice still has to be paid.

## Before checkout: short answers

**Can I get a refund if the server doesn't work out?** No. Nothing in the Cloud VPS policy returns money for a monthly or annual term.

**How fast is setup?** ColoCrossing's FAQ says automatic provisioning with credentials within minutes.

**Can I install Windows?** Yes, 2016, 2019 and 2022 templates are listed as "Trial". No licence key comes from ColoCrossing.

**Can I move the server to another city later?** Standard-priced plans can be moved by ticket, subject to stock, with downtime and a new IP. Promotional plans can't move at all.

**Can I send email from it?** Only after a ticket gets port 25 opened, and that's discretionary.

**IPv6 or an API?** Neither.

**What can I pay with?** Card, PayPal, ACH, wire transfer and check are the methods ColoCrossing's master agreement lists. That agreement also mentions a 3.5% service charge on invoices paid by card or PayPal, which the VPS order form doesn't display, so confirm the total in the cart if the exact figure matters.

## Which plan to order

- One small site, a proxy, a WireGuard node or a Telegram bot: **1 GB at $3.95/mo**.
- The same plus a database, Docker builds or two or three low-traffic sites: **2 GB at $6.95/mo**.
- A control panel with several sites: **4 GB at $13.95/mo**, plus cPanel Admin at $27/mo rather than Solo at $23.
- Anything that genuinely needs 8 GB or more: **8 GB at $24.95/mo** and up, billed monthly. Check stock first, since the 12 GB and 16 GB plans were both showing 0 available when the store was last checked.
- Annual prepay only pays off on the promo 1 GB and 2 GB, at $17.99 and $29.99. Those undercut the standard yearly cost by $29 and $53 while giving up 5 and 10 GB of disk. On the 4 GB and 8 GB promos you surrender 40 and 85 GB of SSD, which is a worse trade than the price suggests.

Two things to confirm before you submit: the region in the cart, because it's locked forever on a promo plan and a downtime-and-new-IP job otherwise, and the stock level, which only appears inside the store rather than on the marketing page.

👉 [Open the ColoCrossing cloud store and place the order](https://cloud.colocrossing.com/aff.php?aff=2350)
