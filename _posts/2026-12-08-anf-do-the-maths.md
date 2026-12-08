---
layout*: post
date: 2026-12-08 10:00
title: Do the Maths - 5–10% QoS vs. the Average Cost of a Breach
subtitle: No licence, no add-on, just more QoS. The sum isn't hard.
cover-img: /assets/img/qos-arp-banner-plain.png
thumbnail-img: /assets/img/qos-arp-thumbnail.png
share-img: /assets/img/anf.png
tags: [Blog, Azure, Azure NetApp Files, Terraform, Backup, Replication, W365 Cloud PC, Zone Redundant]
author: Anthony Mashford
---

## Introduction

Every so often a cloud feature turns up that costs nothing to licence, takes a couple of clicks to switch on, and protects the thing your business would least like to lose. And then a surprising number of people don't switch it on.

Azure NetApp Files advanced ransomware protection (ARP) is one of those features. Microsoft's documentation says it is available at no additional cost. No SKU, no add-on, no awkward call with procurement. You enable it on a volume and it gets on with things.

There is one catch. Microsoft recommends adding 5 to 10 percent to your QoS capacity, because watching every write for signs of trouble isn't free in performance terms. So the obvious question is whether that's worth paying for.

Let's do the maths. It won't take long.

## What it actually does

ARP sits at the storage layer and learns what normal looks like for each protected volume. It builds a profile from three things: the file extensions in the volume, the entropy of the data being written, and the I/O patterns. Ransomware is fairly unsubtle once you know what to look for. Sudden bursts of high-entropy writes, files being renamed to extensions nobody has seen before, and a flurry of creates and deletes all stand out against a known baseline.

When ARP spots something suspicious, it takes a protective snapshot of the volume and sends an alert to the Azure Activity log. Your team then looks at the attack report (kept for 30 days) and either restores from the snapshot or marks the alert as a false positive. Marking false positives teaches it about your workload, so it gets less jumpy over time.

![How advanced ransomware protection works](/assets/img/how-it-works.png)

To be clear about what this isn't: ARP doesn't stop ransomware getting in. That's still the job of your endpoint protection, identity controls and network security, and if those are held together with optimism, ARP won't fix that. What it gives you is a clean recovery point, taken automatically, at the moment things start going wrong. That's the difference between "we lost the morning" and "we lost the quarter".

## The headroom bit

Here's the setup for the sums. A 10 TiB volume on the Standard service level, in UK South, using manual QoS. Standard gives you 16 MiB/s of throughput per provisioned TiB, so 10 TiB gets you 160 MiB/s.

Add 10 percent headroom and you provision one more TiB. That's another 16 MiB/s, which gives ARP room to inspect I/O without your users noticing.

![Where the 10% goes](/assets/img/headroom.png)

A small but honest point: capacity pools grow in 1 TiB increments. If this volume sits alone in a 10 TiB pool, you can't add half a terabyte, so your "5 to 10 percent" is really 10 percent. If the pool already has some slack, you may be able to absorb it for less, or for nothing.

## The cost

Standard capacity lists at $0.000202 per GiB per hour in UK South. Converted to sterling (GBP) at roughly 0.75, that comes out at:

| | Capacity | Per month | Per year |
|---|---|---|---|
| The volume itself | 10 TiB | ~£1,135 | ~£13,620 |
| 5% headroom | 0.5 TiB | ~£57 | ~£680 |
| 10% headroom | 1 TiB | ~£114 | ~£1,360 |

So, about £114 a month. Less than a team lunch. Considerably less than the biscuit budget at some organisations I could mention.

## The other side of the sum

IBM's Cost of a Data Breach Report 2026 puts the average UK breach at £3.13 million. The global average hit a record $4.99 million, and the US average is $11.5 million, so UK readers are getting off comparatively lightly. "Comparatively" is doing a lot of work there.

Divide one by the other. An average UK breach would pay for 10 percent ARP headroom on that volume for roughly **2,300 years**. At 5 percent, about 4,600 years.

![One year of protection vs. one bad day](/assets/img/cost-comparison.png)

I made that chart to scale. The blue bar is there. You may need to zoom in.

And that's before you count the cost that never appears on an invoice. IBM's report also shows the average time to identify and contain a breach climbing to 247 days. That's eight months of incident calls, forensics, regulator correspondence and very long board meetings. A protective snapshot taken in the first few minutes of an attack doesn't make that go away, but it changes the recovery conversation completely.

## Before you go and enable it everywhere

ARP isn't the right answer for every volume, and it's better to know that before the alerts start.

**It works best on** home directories, file shares, and image and video stores. These are workloads with a stable, predictable pattern, which is exactly what anomaly detection needs.

**It'll be noisy on** dev/test volumes that create and delete hundreds of thousands of files in a few seconds. To ARP, that looks a lot like an attack. It's also less effective where the application encrypts data itself, because everything already looks like high-entropy noise. It can still catch suspicious renames and file activity there, but you lose the entropy signal.

**Expect some false positives on** workloads that legitimately generate new file extensions, such as EDA output or some healthcare record systems. Mark them, and it learns.

**Mind the limits.** Microsoft recommends no more than 10 protected volumes per subscription. If you need more, raise a support request. Start with the volumes that would hurt most to lose.

**Snapshots aren't backups.** ARP snapshots live inside the volume. If the volume itself is lost, so are they. Pair ARP with Azure NetApp Files backup and you get the automatic anti-ransomware periodic backups too. Belt, braces, and a spare pair of trousers.

## The verdict

ARP is free to licence and quick to enable. It does need a modest amount of extra QoS capacity, around £114 a month on a 10 TiB Standard volume in UK South. Set against a £3.13 million average breach, that isn't really a cost decision. It's a rounding error with a security benefit attached.

Pick your most important volumes. Check they suit the feature. Add the headroom. Switch it on.

Then go and check your backups, because you were going to do that anyway. Weren't you?

---

*Pricing is UK South list price at the time of writing, converted from USD at approximately 0.75 and rounded. Your actual GBP rate, region, reservations and pool layout will change the numbers, so run your own figures through the Azure pricing calculator. Breach figures are from the IBM Cost of a Data Breach Report 2026.*

### Further reading

- [Understand Azure NetApp Files advanced ransomware protection](https://learn.microsoft.com/en-us/azure/azure-netapp-files/advanced-ransomware-protection)
- [Configure advanced ransomware protection for Azure NetApp Files volumes](https://learn.microsoft.com/en-us/azure/azure-netapp-files/ransomware-configure)
- [IBM Cost of a Data Breach Report 2026](https://www.ibm.com/reports/data-breach)
