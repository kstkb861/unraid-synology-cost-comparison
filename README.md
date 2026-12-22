# Unraid vs Synology: Which Should You Buy, What Do the First Three Years Cost, and When Is the $49 License Enough? (Plan Table + Drive-Mixing Reality Check)

Buy a Synology if you want a finished box with one warranty, an interface you never have to think about, and mobile apps that work the day you unbox it. Buy Unraid if you want to choose the hardware, add a drive whenever one goes on sale, and run containers and virtual machines without hitting a soldered-RAM ceiling. Unraid's software costs **$49 one-time for six storage devices**, $109 for unlimited devices, or $249 with lifetime updates, while a Synology DS925+ is roughly **$1,069 for the chassis alone**, drives not included.

Both handle mixed drive sizes, both run Plex, and both will store your files fine. What separates them is who owns the hardware, who owns the support ticket, and what happens on the day you lose more disks than your parity covers.

> **Most people: a Synology.** Storage, photo backup, phone access, done in an afternoon. One vendor, one warranty.
> **Builders and data hoarders: Unraid Starter at $49.** Six storage devices, no drive compatibility list, any mix of sizes. Move to Unleashed at $109 only when you pass six devices.
> 👉 [See the current Unraid license prices](https://unraid.net/pricing?via=a68991)

## All Unraid licenses, side by side

| Plan | Storage devices | Updates included | Price (USD, one-time) | Best for | Get it |
| --- | --- | --- | --- | --- | --- |
| Free trial | No limit for 30 days | n/a | $0 | Testing your hardware before paying | [Start the 30-day trial](https://unraid.net/trial?via=a68991) |
| Starter | Up to 6 | 1 year, then optional $36/yr | **$49** | 4–6 bay builds | [Get Starter](https://unraid.net/pricing?via=a68991) |
| Unleashed | Unlimited | 1 year, then optional $36/yr | **$109** | 8+ bays, arrays that keep growing | [Get Unleashed](https://unraid.net/pricing?via=a68991) |
| Lifetime | Unlimited | Lifetime | **$249** | Servers you plan to keep 5+ years | [Get Lifetime](https://unraid.net/pricing?via=a68991) |

Prices are per server, in US dollars, and Unraid's own terms state that all sales are final with no refunds. Basic, Plus and Pro are legacy keys that are no longer sold; existing holders keep lifetime updates, which is why old forum posts quote $59, $89 and $129 and no longer match the checkout page.

Device limits count attached storage devices, not the USB boot stick, and not GPUs or other non-storage hardware.

## How much does Unraid cost over three years?

Starter with continuous updates runs $49 + $36 + $36 = **$121** across three years. Unleashed runs $109 + $72 = **$181**. Lifetime is $249 once.

That makes the break-even points easy to see. Lifetime overtakes Unleashed after about four years of paid extensions ($109 + $144 = $253), and overtakes Starter after roughly six ($49 + $216 = $265). If you expect to still be running this box in 2030, Lifetime is the cheaper path; if you might replace the whole server in two years, Starter is enough and the extension fee is optional anyway. Skip it and the OS keeps working at your current version, but you stop receiving new major releases and eventually security patches.

👉 [Get the Lifetime license](https://unraid.net/pricing?via=a68991) if the server is a long-term fixture.

## Is Unraid cheaper than a Synology NAS?

At two to four bays, usually not. A DS925+ is about $1,069 for the unit, and once you add a case, motherboard, CPU, RAM, power supply, boot device and the license, a DIY build lands near or above that number, without a three-year hardware warranty. The DS925+ ships with a three-year limited warranty, and Synology hardware is tuned for low noise and low idle power in a way a used desktop board is not.

The picture flips at six bays and beyond. Large turnkey enclosures carry a steep premium, Unraid's license is a one-time cost, and if you already own the hardware or buy it second-hand, the comparison stops being close. Six or more drives is where Unraid starts earning its price.

One thing to know before you pay: **Unraid does not offer refunds.** The trial gives you 30 days of full functionality with no device limit, requires an internet connection at boot to validate, and can be extended twice by 15 days, so 60 days total if you ask. Burn in the hardware on the trial first.

👉 [Run the free trial on your own hardware](https://unraid.net/trial?via=a68991) before you spend anything.

## Drive mixing: both do it, the rules differ

Synology's SHR layers standard RAID under the hood so an 8 TB and a 12 TB drive can share one pool, with the extra space on the larger drive counting once at least two drives reach that size. Unraid keeps each data disk as its own file system and dedicates one or two disks to parity. The single rule that matters: **a parity disk must be at least as large as your biggest data disk.**

Beyond that, Unraid lets you add one disk of any size at any time without rebuilding the array. Synology expansion works but means a rebuild, and it stays inside your model's bay count. Neither platform forces every disk down to the smallest drive's capacity, which is the trap traditional RAID sets.

## What happens when more disks fail than your parity covers

This is the difference that matters most for an archive you can't re-download.

Synology stripes data across the array. Lose one disk and it runs degraded and rebuilds from parity. Lose more than your parity level covers and the whole set is gone, exactly as with any RAID 5 or RAID 6 volume.

Unraid doesn't stripe. Exceeding parity protection is still bad, but each surviving disk remains a complete, mountable file system, so you can pull files off the disks that didn't die. If your worst-case plan is "recover what I can from the survivors," that behavior is worth more than any spec-sheet number.

On bit rot: Unraid's default XFS array has no per-block checksums, so it can't detect silent corruption on its own. ZFS pools on Unraid do provide end-to-end checksums and can repair from a good copy on a redundant pool. Synology's Btrfs can detect corruption in shared folders where data checksums were enabled, and repair requires a supported redundant RAID layout and a healthy volume. If checksums are your top priority, a ZFS-based system is the more direct answer than either of these two.

## Synology's drive list still exists, just smaller

Synology announced in April 2025 that its 2025 Plus models would only support its own and certified drives, then reversed most of that with DSM 7.3 in October 2025. As of now, the 2025 desktop Plus models such as the DS925+ work with third-party hard drives and 2.5-inch SATA SSDs. **M.2 NVMe storage pools and cache drives still need a drive from Synology's compatibility list.**

Two other restrictions are easy to miss. Synology's spec sheets state it will not provide complete product warranty or technical support if non-Synology memory modules are used for expansion, and full drive functionality on enterprise and rackmount models is still tied to the compatibility list. Check the list for your exact model before you order drives, because the policy has tightened across recent generations even after the rollback.

Unraid has no compatibility list and never has. It does require 64-bit x86 hardware and supported storage and network controllers, which is a different kind of restriction but a cheaper one to work around.

## Docker, VMs, and the Plex transcoding trap

Unraid ships native Docker plus Community Applications for one-click installs, and KVM virtual machines with GPU passthrough on every license tier. That last part matters for media: a dedicated GPU passed through to a Plex or Jellyfin container handles ten or more simultaneous transcodes, where a NAS CPU handles one or two.

Synology runs Docker through Container Manager and VMs through Virtual Machine Manager, and VMs are limited to Plus-series models and above; J-series units can't run them at all. Container Manager also ships an older Docker build inside DSM, which occasionally matters when a compose file assumes a newer engine.

The trap is hardware transcoding. The DS925+ uses an AMD Ryzen V1500B, which has no Intel Quick Sync, so it cannot do Intel hardware transcoding at all. The older DS423+ uses a Celeron J4125 with Quick Sync and transcodes better than the newer, more expensive model. If Plex transcoding is the reason you're buying a NAS, check the CPU before the model number.

## Performance: striping versus one disk at a time

Synology's SHR and RAID 5 stripe reads across drives, so four HDDs can deliver 400 MB/s or more on sequential transfers. Unraid's array doesn't stripe: each file lives on a single disk, so reads top out around 180–200 MB/s on a modern HDD, and direct writes around 150–180 MB/s. Add an NVMe cache pool and writes hit NVMe speeds before the mover flushes them to the array in the background.

For a 2.5GbE network, single-disk reads are the real ceiling on Unraid, and it's usually fine. Multiple simultaneous streams spread across different disks, and the cache absorbs bursts.

## Can you install Unraid on a Synology NAS?

No supported way exists. Synology's current ARM models can't run it at all, since Unraid requires a 64-bit x86 processor, and while the Plus models are x86, Synology provides no supported method to boot another operating system and its warranty excludes a NAS used outside its documentation. Unraid doesn't list Synology hardware as supported either.

What works: run an Unraid server next to the Synology and share files over SMB, or buy a prebuilt that ships with Unraid already installed if you want the software without the assembly.

## Who should buy neither

If you only need file shares and backups and have no interest in Docker or VMs, an appliance without an app platform does the job for less, and UniFi's UNAS line starts around $199 for two bays with no license to buy. If you want a NAS built around ZFS with end-to-end checksums, TrueNAS is the more direct fit. If your time is worth more than the hardware premium and you never want to debug a boot device, buy the Synology and stop reading comparisons.

## FAQ

**Is Unraid a subscription now?**
No, but it isn't purely one-time either. Starter and Unleashed are perpetual licenses that include one year of updates, after which a $36 annual extension is optional. Stop paying and the OS keeps running at your current version; you just stop getting new releases, and eventually security patches once your minor version reaches end of life. Lifetime includes updates for the life of the product.

**Can both mix different drive sizes?**
Yes. Synology does it through SHR, Unraid through independent data disks plus parity, with the rule that parity must be at least as large as your largest data disk.

**Which is better for Plex?**
Unraid, if you'll pass a GPU through for transcoding. Synology is fine for direct play and for one or two transcodes on a Quick Sync model, but the DS925+'s AMD chip rules out Intel hardware transcoding entirely.

**What if my Unraid USB boot device dies?**
The first license transfer to a new device can be done at any time; after that, transfers are allowed once every 12 months through the automated system.

**Can I move from Synology to Unraid without losing data?**
Plan a full copy over the network with checksums verified on both sides, and keep the old array intact and read-only until the hashes match. Don't plan on pulling the Synology drives and reading them directly in an Unraid box.

## So which one?

Three rules cover almost every buyer:

- **Two to four bays, want it working this weekend, no GPU plans:** a Synology DS925+ or DS423+ depending on whether you need Quick Sync. Check the drive compatibility list for the exact model before ordering disks.
- **Six or more bays, or hardware you already own:** Unraid Starter at $49, upgrading to Unleashed only when you pass six devices.
- **Keeping the server five years or more:** Unraid Lifetime at $249 beats paying $36 a year forever, and beats the four-year Unleashed path by about $4.

Before you check out, confirm three things: that your motherboard and controllers are x86-64 and supported, that you've actually run the trial on that hardware, and that you're at peace with no refunds. Then pick the tier that matches your drive count today, not the one you might need in 2031.

👉 [Compare the current Unraid tiers and buy the right one](https://unraid.net/pricing?via=a68991)
