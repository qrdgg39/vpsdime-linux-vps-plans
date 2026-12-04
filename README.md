# Buy VPSDime VPS: Which of the 11 Linux Plans Do You Need, What Does $5 Actually Get You, and What Will You Really Pay Each Month? (Full Plan Table)

VPSDime's Linux lineup runs from **$5.00/month** for 2 vCPU, 4GB of dedicated RAM, 20GB of storage and 1TB of transfer up to **$336/month** for 4 vCPU and 288GB of RAM. All eleven plans are listed at monthly USD rates and carry a 72-hour money-back guarantee on a first order.

The $5 plan is the only one of the eleven with 2 cores. The other ten all ship 4 vCPU, so if your workload wants four cores, your real entry price is $7/month. Below is the full table, the per-gigabyte math that tells you which plan you need, and the add-on prices that can double a small bill.

> **Quick pick:** a single small site, a bot, a Docker host, or a database that fits in 4GB belongs on the **$5 plan**. Anything that needs four cores starts at **$7** for 6GB, 30GB and 2TB. Above that you are buying RAM at a flat rate per gigabyte.
> 👉 [Check the current VPSDime Linux plan lineup](https://vpsdime.com/a/4877)

## All 11 Linux VPS plans

Every plan uses Intel Xeon Gold CPUs, a 10Gbps uplink, one public IP, optional IPv6, and 2N power redundancy at the host level.

| Plan (RAM) | vCPU | Storage | Transfer | Price | Order |
| --- | --- | --- | --- | --- | --- |
| 4GB ECC | 2 | 20GB | 1TB | $5.00/mo | [Order the 4GB plan](https://vpsdime.com/a/4877) |
| 6GB ECC | 4 | 30GB | 2TB | $7.00/mo | [Order the 6GB plan](https://vpsdime.com/a/4877) |
| 12GB ECC | 4 | 60GB | 4TB | $14.00/mo | [Order the 12GB plan](https://vpsdime.com/a/4877) |
| 18GB ECC | 4 | 90GB | 6TB | $21.00/mo | [Order the 18GB plan](https://vpsdime.com/a/4877) |
| 24GB ECC | 4 | 120GB | 8TB | $28.00/mo | [Order the 24GB plan](https://vpsdime.com/a/4877) |
| 30GB ECC | 4 | 150GB | 10TB | $35.00/mo | [Order the 30GB plan](https://vpsdime.com/a/4877) |
| 36GB ECC | 4 | 180GB | 12TB | $42.00/mo | [Order the 36GB plan](https://vpsdime.com/a/4877) |
| 72GB ECC | 4 | 360GB | 24TB | $84.00/mo | [Order the 72GB plan](https://vpsdime.com/a/4877) |
| 108GB ECC | 4 | 540GB | 36TB | $126.00/mo | [Order the 108GB plan](https://vpsdime.com/a/4877) |
| 144GB ECC | 4 | 720GB | 48TB | $168.00/mo | [Order the 144GB plan](https://vpsdime.com/a/4877) |
| 288GB ECC | 4 | 1440GB | 96TB | $336.00/mo | [Order the 288GB plan](https://vpsdime.com/a/4877) |

One spec caveat worth knowing: the product page calls the drives enterprise NVMe, while the order pages describe enterprise-grade SSDs in RAID10. Both mean fast local storage, but the exact drive type is not stated consistently, so don't buy on the assumption of NVMe alone.

## The pricing is linear, so stop hunting for a sweet spot

Divide price by RAM across the ten larger plans and you get **$1.167 per GB of RAM, every single time**: $7 for 6GB, $14 for 12GB, $84 for 72GB, $336 for 288GB. Storage is locked at five times the RAM (20GB at 4GB, 1440GB at 288GB). Transfer from 6GB up runs at 1TB per 3GB of RAM (2TB at 6GB, 96TB at 288GB).

That kills the usual question of which tier is the best deal. Moving up a tier buys proportionally more of everything and nothing else. Choosing a plan is a pure capacity exercise: work out your RAM ceiling, add headroom, and the price follows.

The $5 plan is the exception on three counts at once. It is the only 2-core plan. It charges **$1.25 per GB** rather than $1.167. It gives 1TB of transfer for 4GB where the pattern would suggest about 1.33TB. It is still the cheapest way onto the platform, and it is also the thinnest deal in the lineup per dollar spent.

For most small projects the honest answer is the $7 plan. Two dollars buys you two more cores, 50% more RAM, 50% more storage and double the transfer. A 4GB container with 2 shared cores runs a blog, a Telegram bot, a small API or a Docker stack of a few containers comfortably. It becomes tight the moment you add a database, a queue worker and a build job on the same box, and that is exactly the situation where the extra $2 settles the argument.

## LXC: three limits to accept before you pay

These are containers, not virtual machines. VPSDime runs the Linux line on LXC and is upfront about what that changes.

**You cannot use your own kernel.** VPSDime's own FAQ says that if you need a custom kernel or the ability to use all CPU resources at all times, you should buy the Premium VPS line instead. On the Linux line the kernel is shared with the host, which is what lets upgrades happen without a reboot and is also what rules out kernel modules, custom boot parameters and anything else that assumes you own the boot process.

**You cannot install Windows.** Windows runs on a separate Hyper-V product line with licenses included.

**CPU is shared, memory and disk are not.** RAM and storage are fully dedicated to your container around the clock. CPU and network are shared with neighbours on the same host node. VPSDime says it does not oversell, selects neighbours by hand and load-balances hosts automatically, which addresses the noisy-neighbour problem without changing the underlying fact that you have 4 vCPU of shared capacity rather than 4 reserved cores.

What works: Docker is fully supported. Swarm and Kubernetes "might need some tweaking," per the FAQ. NFS, FUSE, TUN/TAP and GRE are enabled out of the box and VPN software runs fine, which matters if you are building a tunnel or a private network.

Upgrades and downgrades happen through LXC with no downtime, from 4GB to 288GB with a few clicks in the client area, and reinstalls take seconds. The order page lists 22 images: Ubuntu 26.04, 24.04 and 22.04; Debian 13 and 12; AlmaLinux 10 and 9; Rocky Linux 10 and 9; CentOS 10 and 9 Stream; Fedora 43 and 42; Arch; openSUSE 16; Alpine 3.23 and Edge; Void; Devuan Excalibur; Slackware; Oracle Linux 9. There are also one-click installs for Coolify, Immich, Traccar and Code Server.

## What the $5 plan costs once you add the extras

The monthly price is not always the monthly bill. Every add-on below is priced on the same page as the plans.

| Add-on | Price | Notes |
| --- | --- | --- |
| Nightly backups | $5.00/month | 3-day retention, **off by default** |
| Offloaded MySQL | $20 one-time | Managed from the client area |
| Remote desktop setup | $20 one-time | Installs xFCE, GNOME or similar |
| Varnish setup | $20 one-time | Cache install and config |
| FTP server setup | $10 one-time |  |
| cPanel hardening | $25 one-time | Firewall plus common settings |
| Server management | $10 per 10 minutes | Human technician time |
| Extra vCPU | $5.00/month | Per core |
| Extra storage | $2.50 per 10GB | Monthly |
| DNS hosting | Free | Any registrar, managed in the panel |

Two of these numbers deserve a second look. Adding nightly backups to the $5 plan makes it $10/month, a 100% increase on the smallest plan. The $25 cPanel hardening fee equals five months of the entry plan. Neither is unreasonable for what it is, but both belong in the budget before you click order rather than after.

The extra-vCPU pricing has a cleaner conclusion. Adding one core to the $5 plan costs $5/month, so $10/month for 3 cores, 4GB, 20GB and 1TB. The $7 plan gives 4 cores, 6GB, 30GB and 2TB. Buying capacity as an add-on is worse value than stepping up a tier every time, on this price sheet.

If you want to stop paying for someone else's idea of a managed server, keep in mind that VPSDime is self-managed: support answers questions on a best-effort basis, and actual administration is billed at $10 per 10 minutes.

👉 [Start an order and choose your plan, location and OS](https://vpsdime.com/a/4877)

## Locations, provisioning and what "self-managed" means in practice

The 12GB order page lists four data centres: **Dallas, Los Angeles, Amsterdam and London**. The product page separately claims 6 geographically diverse locations across 2 continents. Both statements come from VPSDime, and the order form only offers the four. If a specific city matters to your latency budget, confirm it at checkout rather than assuming a sixth location exists.

First orders go through manual screening, so expect a **10 to 15 minute delay** before the container is live. After that, reinstalls take seconds from the client area. Servers arrive with OpenSSH pre-installed, so SSH works immediately, and you can add a desktop environment and connect over remote desktop if you prefer a GUI.

On reliability, VPSDime advertises a 99.99% power and network SLA with service credits for shortfalls, and claims support replies within 15 minutes. Support is ticket-based and self-managed in scope: technicians help you find the answer, they do not log in and run your server.

For attacks, the network absorbs small to medium DDoS traffic and null-routes larger floods automatically. VPSDime recommends putting websites behind Cloudflare. IPv6 is available in multiple locations, but you have to contact support to confirm it for your chosen data centre.

## Who should buy a different VPSDime product

Three situations where the Linux line is the wrong purchase, with prices from the same vendor so you are not sent hunting elsewhere.

**You need your own kernel or guaranteed full CPU.** The Premium VPS line runs KVM with fully dedicated resources: 1 CPU, 4GB ECC, 60GB, 2TB and 10Gbps at $20.00/month, or 2 CPU, 8GB ECC, 120GB and 4TB at $40.00/month. That is roughly three times the price of the equivalent Linux plan, and it buys the two things containers cannot give you.

**You need Windows.** The Windows VPS line runs Hyper-V with the license included, starting at $15.00/month for 2 CPU, 6GB ECC, 50GB and 4TB on a 10Gbps port.

**You need someone to run the server.** VPSDime does not sell a managed tier. The closest thing is the $10 per 10 minutes technician rate, which is fine for a one-off fix and expensive as an operating model.

## FAQ

**Can I run Docker?** Yes, fully supported. Swarm and Kubernetes may need tweaking.

**Is there a refund?** Yes, a 72-hour money-back guarantee on a first order. That window is short compared with hosts offering 14 or 30 days, so plan your testing inside it rather than after it.

**Are backups included?** No. Backups are off by default and cost $5/month with 3-day retention.

**Can I upgrade later?** Yes, up or down, with no downtime, through the client area.

**Can I install any Linux distribution?** From the image list, yes, including Arch, Alpine, Void and Slackware alongside the mainstream Ubuntu, Debian, AlmaLinux and Rocky options.

**Do I get root?** Yes, full root, with SSH key or password login and an optional separate non-root user.

**How fast is setup?** 10 to 15 minutes on a first order because of manual screening, seconds for reinstalls.

## Which plan to order

- **A blog, bot, API or a handful of Docker containers under 4GB:** the $5 plan, 2 vCPU, 4GB, 20GB, 1TB.
- **Anything that needs 4 cores, or that will run a database next to the app:** the $7 plan. It is the cheapest 4-core option and the best value in the lineup.
- **12GB and above:** pick by RAM ceiling. Every tier charges the same $1.167/GB with storage and transfer scaled to match, so there is no clever jump to make.
- **Custom kernel, kernel modules, or guaranteed CPU:** Premium VPS at $20/month.
- **Windows:** Windows VPS at $15/month.

Two things to settle before you pay. Confirm the data centre on the order form matches the one you planned around, since the site advertises six locations and the checkout shows four. Decide on the $5 nightly backup up front, because it doubles the cost of the entry plan and is not included by default. Whether longer billing terms exist and how renewals are priced is not stated on the plan pages, so ask support if you intend to stay past the first month.

👉 [Open the VPSDime order page and pick the plan that matches your RAM ceiling](https://vpsdime.com/a/4877)
