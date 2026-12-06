# FlipperHost Dedicated Server: What Do the $99–$189 Plans Include, Which One Fits, and What Should You Confirm Before Ordering? (Full Spec Table, Bandwidth, cPanel and Refund Notes)

FlipperHost lists four dedicated servers at **$99, $139, $149 and $189 per month**. All four are Intel Core2Duo or Xeon E3-generation machines with DDR2/DDR3 memory and 10,000 RPM SATA disks, all ship with a /29 block (five usable IPs), 3 Gbps of DDoS filtering and full root access, and all are semi-managed rather than fully managed.

Two things decide whether that is good value for you. First, the official pages contradict themselves on bandwidth and on whether cPanel is included. Second, the dedicated line sits outside the company's money-back guarantee. Both are covered below, with the exact wording FlipperHost publishes.

> **Quick pick:** if you need cheap outbound traffic on a 100 Mbps port, take the **$99** box. If you want 32 GB of RAM and the only 1 Gbps port in the lineup with a fixed 20 TB allowance, take the **$149** box. If you need four disks in hardware RAID-10 and can live with 100 Mbps unmetered, take the **$189** box. 👉 [See all four dedicated configurations and current prices](https://www.flipperhost.com/dedicated-server.php?aff=395)

## All four dedicated plans side by side

| Processor | Memory & storage | Port & transfer | IPs & DDoS | Price | Order |
| --- | --- | --- | --- | --- | --- |
| Intel Core2Duo E5200, dual core 2.50 GHz, 2M cache, 800 FSB | 8 GB DDR2-667/800 · 1 TB SATA 10,000 RPM | 100 Mbps uplink, unmetered | /29, 5 usable · 3 Gbps | **$99/mo** | [Order the $99 plan](https://www.flipperhost.com/billing/cart.php?a=add&pid=241&aff=395) |
| Intel Xeon E3-1230v2, quad core 3.3 GHz, 8M cache, 1333 FSB | 16 GB DDR3-1333/1600 · 1 TB SATA 10,000 RPM | 100 Mbps uplink, unmetered | /29, 5 usable · 3 Gbps | **$139/mo** | [Order the $139 plan](https://www.flipperhost.com/billing/cart.php?a=add&pid=214&aff=395) |
| Intel Xeon E3-1241v3, quad core 3.50 GHz, 8M cache, HyperThreading | 32 GB DDR3-1333/1600 · 1 TB SATA 10,000 RPM | **1 Gbps uplink, 20 TB** | /29, 5 usable · 3 Gbps | **$149/mo** | [Order the $149 plan](https://www.flipperhost.com/billing/cart.php?a=add&pid=204&aff=395) |
| Intel Xeon E3-1241v3, quad core 3.50 GHz, 8M cache, HyperThreading | 32 GB DDR3-1333/1600 · **4 × 1 TB HW RAID-10 SATA 7,200 RPM** | 100 Mbps uplink, unmetered | /29, 5 usable · 3 Gbps | **$189/mo** | [Order the $189 plan](https://www.flipperhost.com/billing/cart.php?a=add&pid=193&aff=395) |

The include list on the same page adds free server monitoring with response, full root access, a free 100 Mbps uplink port, "latest stable build of CentOS" and **5,000 GB of premium bandwidth**. Keep that 5,000 GB number in mind; it conflicts with the table above.

## What each plan is actually for

**$99: an old dual-core with a big unmetered port.** The Core2Duo E5200 is a 2008-era chip, paired here with DDR2 memory. As a compute box it is slow by any current standard. What you are buying is 100 Mbps unmetered, five usable IPs and 3 Gbps of filtering for under a hundred dollars. That fits backup targets, file mirrors, a secondary DNS or mail node, a lab machine, or a stack of low-traffic sites that need many IPs more than they need CPU. It does not fit a busy database or anything with heavy PHP execution.

**$139: the general-purpose pick.** Forty dollars more buys a quad-core E3-1230v2 and doubles RAM to 16 GB. If you told me you wanted "a dedicated server" without further detail, this is the one I would point at, because most small hosting workloads hit the RAM ceiling on 8 GB long before they hit a CPU ceiling.

**$149: the only 1 Gbps machine.** Same drive as the $139 plan, but 32 GB of RAM, a 3.50 GHz E3-1241v3 with HyperThreading, and the sole 1 Gbps port in the lineup. Note the transfer allowance: 20 TB a month averages roughly 7.7 MB/s, while a 100 Mbps port running flat out for 30 days would move about 32 TB. The gigabit port here is burst capacity for traffic spikes, not permission to push sustained gigabit. If your plan is "serve a lot of bytes every day," the unmetered 100 Mbps plans actually carry more monthly volume.

**$189: same CPU and RAM, different disk and port.** Compared with the $149 box you gain four 1 TB drives in hardware RAID-10 (roughly 2 TB usable) instead of a single disk. You lose the gigabit port and the fixed 20 TB allowance, dropping back to 100 Mbps unmetered, and the drives are 7,200 RPM rather than 10,000 RPM, so single-disk latency is worse while aggregate throughput and redundancy are better. Buy this for data you cannot afford to lose to one disk failure, not for speed.

One more spec detail to check: the section heading on the dedicated page advertises "RAID-10 SAS/SSD Servers," but no row in the table lists SAS or SSD. Every plan states SATA. Ask what is actually installed in the chassis you are buying.

## Four things to confirm before you pay

**1. How much bandwidth you really get.** The table says unmetered on three plans. The include list says 5,000 GB of premium bandwidth. The $149 row says 1 Gbps and 20 TB. Three different answers on one page. Ask which applies to your chosen plan, whether the port is rate-limited or the transfer is metered, and what happens when you exceed the allowance.

**2. Whether cPanel costs extra.** The dedicated page lists "cPanel and WebHost Manager" as included. FlipperHost's separate licensing page sells cPanel/WHM for dedicated servers at **$29.95/mo** on its own network and **$39.95/mo** for servers outside it, and states that only Fully Managed packages come with a free copy. If a license turns out to be extra on the $99 plan, your real monthly cost is **$128.95**, not $99. Get the answer in writing before checkout. 👉 [Check the $99 plan's current configuration](https://www.flipperhost.com/billing/cart.php?a=add&pid=241&aff=395)

**3. The hardware generation.** DDR2 on the entry box, DDR3 on the rest, SATA disks throughout, CentOS as the default OS, and no NVMe option published anywhere on the dedicated page. If your application depends on fast random I/O or a modern kernel and OS release, confirm the exact CPU, disk model and OS image first.

**4. The refund position.** Shared and reseller hosting carry a 30-day money-back guarantee, with a cancellation policy that allows up to 45 days under certain conditions. Dedicated servers are excluded from that policy, and a terms excerpt states plainly that dedicated servers have no money-back guarantee at all. Budget for the first invoice as non-refundable unless billing tells you otherwise in writing.

## What "semi-managed" covers, and where it stops

The free included work is more than pure unmanaged, and it is worth knowing exactly where the line sits:

- initial server configuration and security hardening
- reboots on request
- website migrations
- operating system and control panel installation and configuration
- OS and control panel updates when you request them
- monitoring of CPU, memory and disk, with response

Root access is yours, so you can run whatever you like. What is not covered: third-party applications and custom scripts fall outside normal hosting administration and can be billed as paid technical support. Support runs 24/7 by ticket and live chat, in English, and dedicated-server SLA reviews are handled during weekday business hours.

## Delivery time, uptime credit and disk failures

Provisioning is not instant. FlipperHost states that a dedicated server can take **up to 72 hours** to activate after payment clears, so do not plan a migration for the same afternoon.

The uptime guarantee is **99.9%**, calculated monthly. Credits are not automatic: you have to submit a request within **seven business days** of the incident. Scheduled maintenance, problems caused by your own configuration, DDoS attacks and third-party failures are excluded from the calculation.

Hardware failures have a targeted replacement window of about **1–3 hours**. Downtime beyond that can generate credits that scale with the outage length, up to the value of one month's service fee.

## Locations, ports and DDoS upgrades

Dedicated servers are offered from **Los Angeles, Miami, Dallas, Atlanta and Amsterdam**. Standard connectivity is a 100 Mbps port, with 1 Gbps available on selected systems. Every plan includes **3 Gbps** of DDoS mitigation; larger scrubbing packages scale into the hundreds of gigabits, with a 10 Gbps package starting around **$300/mo** plus a setup fee and clean-traffic charges, and 20/30 Gbps tiers costing more.

The company behind the brand has operated since 2009 as part of the Invest Lion group, with billing available in USD, EUR and TRY.

## Who should not buy one of these

Skip FlipperHost dedicated servers if any of the following describes you:

- you need NVMe storage, current-generation EPYC or Xeon Scalable hardware, or published benchmarks before you commit
- you want a fully managed server where someone else owns the OS and the application stack
- you need a refund window as your safety net for a first purchase
- you need the server online within the hour
- your workload is single-thread bound and depends on modern CPU performance

In those cases the sensible alternatives are a current-generation dedicated box from a provider that publishes its CPU model and offers hourly billing, or a large KVM VPS if you do not actually need a whole chassis. On the FlipperHost side, the managed VPS range with cPanel included is the closer fit for anyone who wants the panel handled.

## Final rules for picking one

- **Under $100 and traffic matters more than CPU** → the $99 Core2Duo plan, with the understanding that it is a 2008-era platform.
- **A normal small hosting business or a handful of busy sites** → the $139 plan. The jump from 8 GB to 16 GB of RAM is the upgrade you will feel.
- **You need RAM headroom plus burst bandwidth** → the $149 plan, remembering that 20 TB is a monthly ceiling, not a gigabit firehose.
- **Disk redundancy is the requirement** → the $189 plan, and accept the slower 7,200 RPM drives and 100 Mbps port as part of that trade.

Before you pay, get two answers in writing from sales: whether cPanel is included at your price, and what your bandwidth allowance actually is. Then confirm the renewal rate on the invoice, since none of these prices should be assumed to be locked forever.

👉 [Compare the four FlipperHost dedicated servers and order the one that fits](https://www.flipperhost.com/dedicated-server.php?aff=395)
