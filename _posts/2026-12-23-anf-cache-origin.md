---
layout*: post
date: 2026-12-22 17:00
title: Azure NetApp Files Is Now the Origin
subtitle: FlexCache Goes the Other Way
cover-img: /assets/img/festive-tech-calendar-2026-banner.png
thumbnail-img: /assets/img/festive-tech-calendar-2026-thumbnail.png
share-img: /assets/img/anf.png
tags: [Blog, Azure, Azure NetApp Files, Terraform, Backup, Replication, W365 Cloud PC, Zone Redundant]
author: Anthony Mashford
---

## Festive Tech Calendar 2026

This blog has been written in support of the Festive Tech Calendar 2026. The team are raising money for the [Beatson Cancer Charity](https://www.beatsoncancercharity.org/)

We believe its important to support charities who do great work. This year we hope to rasie £1000 for this awesome charity!

If you would like to donate please visit our [Just Giving Page](https://www.justgiving.com/page/festive-tech-calendar-2026)

---

## Introduction

*Your data moved to Azure. Half your users didn't.*

Plenty of cloud migrations end with an awkward meeting. The applications are in Azure, the data is in Azure, the project team has had its celebratory cake, and then somebody at the factory opens a 40 GB file over the WAN. They go and make a tea. They drink the tea. The progress bar has not been moved by any of this.

Azure NetApp Files (ANF) **cache origin volumes**, now in public preview, are built for that person. Your ANF volume holds the authoritative dataset, and ONTAP clusters outside ANF run FlexCache volumes that keep the busy bits close to the people reading them.

## Haven't we done this one already?

Nearly. [ANF cache volumes](https://learn.microsoft.com/en-us/azure/azure-netapp-files/cache-volumes) put the cache in Azure and leave the origin on external ONTAP storage. Cache origin volumes turn the arrow round.

![Two rows comparing the models. Cache volumes send hot data from an ONTAP origin to an ANF cache. Cache origin volumes send hot data from an ANF origin to an external FlexCache.](/assets/img/01-cache-direction.png)

The names are one word apart, so expect at least one design review where two people agree enthusiastically about opposite architectures. Ask where the full dataset lives. If the answer is Azure, you want a cache origin volume.

## What happens on a read

The first read of a block crosses the WAN, because physics remains undefeated. The FlexCache keeps that data, and later reads come from the local cluster. Only the working set travels, so a site can work against a 100 TiB dataset without owning 100 TiB of disk.

Writes need more thought. In FlexCache's default write-around mode, a write goes to the origin and is acknowledged once it's safe there, so it pays for the round trip. ONTAP also has a write-back mode, but the ANF cache origin pages I've used here don't mention it. Confirm support with Microsoft or NetApp before you design around it.

## A scenario you'll probably recognise

Take a manufacturer running crash simulations on Azure HPC. The jobs write results to ANF in UK South, where the compute sits. The engineers reading those results are in a design office 150 miles away, the test centre wants the same files, and the factory needs the released versions.

![An HPC cluster writes to a 100 TiB ANF origin volume in UK South, which feeds FlexCache volumes at a design office, a test centre and a factory over ExpressRoute or VPN.](/assets/img/02-real-world-topology.png)

You could copy the results to each site. People do. Then you have four versions of the truth and a folder called `FINAL_v3_USE_THIS_ONE`. With an origin and three caches, there's one dataset, and each site pulls only what it opens.

Here's the sum for the design office alone, where 20 engineers each read the same 500 GB result set over a 1 Gbps link:

![Bar chart. Without a cache, 10 TB crosses the WAN in about 22 hours. With a FlexCache, 0.5 TB crosses in about 67 minutes.](/assets/img/04-wan-arithmetic.png)

The first engineer in still waits. The other 19 should buy them a coffee.

The same pattern suits software teams whose build farm moved to Azure while their developers stayed put, because toolchains and libraries get read constantly and change rarely. It also helps with a half-finished migration, where the application has moved but one stubborn site still needs its files.

It's a poor fit if every file is read once, since there's nothing to reuse. Write-heavy sites won't thank you either. And a cache is **not** a DR copy. It holds whatever people happened to open recently, which is a bold recovery strategy.

## Setting it up

This is a job for two teams, or one person with two terminals. Some steps happen in Azure and some on the external ONTAP cluster.

![Seven-step workflow. Azure steps: enable the origin, create the external cluster and SVM, create the cache connection. ONTAP steps: accept the cluster peer within 10 minutes, accept the SVM peer within 10 minutes, create the FlexCache. Finally, check status in Azure.](/assets/img/03-setup-workflow.png)

Get approval for the preview, then register both features. Registration can take up to an hour, so don't start this at 4:30 on a Friday.

```powershell
Register-AzProviderFeature -ProviderNamespace Microsoft.NetApp -FeatureName ANFOriginVolumesExternal
Register-AzProviderFeature -ProviderNamespace Microsoft.NetApp -FeatureName ANFConnections
```

Next, enable the origin property on a new volume or an eligible existing one:

```json
"geoNamespaceProperties": {
  "originVolume": "Enabled"
}
```

Then create the `ExternalCluster`, the `ExternalSvm` beneath it, and one `ExternalCacheConnection` for each cache you plan to build. Those are Azure resources describing your ONTAP side. They don't create anything on it.

Now poll the connection. When `setupStatus` reads `ClusterPeerPending`, Azure hands you a command to run on the ONTAP cluster. Swap in the right IPspace and enter the peering passphrase from Key Vault. When the status changes to `VServerPeerRequired`, there's a second command for the SVM peer.

**You get 10 minutes for each.** Have the ONTAP session open and the passphrase to hand before you start. Discovering that Dave has the cluster login, and that Dave is in Tenerife, will use up most of your window.

Finally, create the cache on the ONTAP cluster. Azure supplies a minimal command in the `ExternalCache` resource's `createCommand` property, and I'd add the size and aggregate yourself:

```text
volume flexcache create -vserver <external-svm> -volume <cache-name> -origin-vserver <origin-svm> -origin-volume <origin-volume> -aggr-list <aggregate> -size <size>
```

Leave out `-size` and you get 10% of the origin. For our 100 TiB volume that's 10 TiB, which may be generous or hopeless. Size it from the data people actually touch.

You're done when the `ExternalCache` shows `state` as `online` and `connectionStatus` as `Connected`. Full steps are in the [configuration guide](https://learn.microsoft.com/en-us/azure/azure-netapp-files/configure-cache-origin-volume).

## The small print that will bite you

| Area | What to know |
| --- | --- |
| Scale | Up to 10 external FlexCache volumes per origin during preview |
| Tooling | REST API or beta SDK, version `2026-08-15-preview`. No command-line support for the external resources yet |
| Network | ExpressRoute or VPN, with ICMP, TCP 11104, TCP 11105 and HTTPS open in both directions between all intercluster LIFs |
| Passphrase | Stored in Key Vault and read by a managed identity with `GET` on that one secret |
| Subscriptions | Cluster peering can't span subscriptions |
| Not eligible | Short-term clones and Azure VMware Solution datastores |
| Replication targets | Quiesce replication before creating the external FlexCache |
| Encryption | If the external cluster can't encrypt the cache, creation needs `-override-encryption=true` |
| Large files | Files over 16 TB need `-is-large-size-enabled true` on the cache. Not supported if the origin is a large volume |
| System Manager | Restricted for this workflow. Use the ONTAP CLI or API |

The one I'd put on a sticky note isn't in the table. **You can't change the origin's capacity pool while a cache connection uses that volume.** If you move volumes between pools to change service level, you'd have to delete every `ExternalCacheConnection` on that volume, make the move, then recreate them. Choose the service level first.

You may also meet the error `Volume must be relocated before it can be used as a cache origin volume`. It's a documented known issue with a [relocation guide](https://learn.microsoft.com/en-us/azure/azure-netapp-files/troubleshoot-volume-relocation). Test your actual candidate volume early, not a fresh one that behaves itself.

Teardown has an order too. Delete the FlexCache on ONTAP, wait for `connectionStatus` to become `Pending` (it should take less than five minutes), then remove the Azure connection.

## What does it cost?

The feature itself adds no ANF charge. You still pay for the ANF capacity, the ONTAP system at the other end, and whatever your connectivity and outbound data transfer cost. Repeat reads served from the cache don't cross the link again, so that last bill is the one with room to shrink.

## Should you use it?

If you already run ONTAP on site and your data now lives in ANF, yes, try it. Pick a read-heavy dataset and one site with a reputation for complaining, because they'll give you the most honest benchmark available.

Keep production away for now. This is a preview, and Microsoft says the APIs may change in ways that break your scripts. Prove the working set, test what users see when the WAN drops, and measure the first read as well as the fast ones.

Then go and tell the factory. They may need to find a new reason to make tea.

---

## References

- [Understand cache origin volumes](https://learn.microsoft.com/en-us/azure/azure-netapp-files/cache-origin-volumes) (includes supported regions)
- [Requirements and considerations](https://learn.microsoft.com/en-us/azure/azure-netapp-files/cache-origin-requirements)
- [Configure a cache origin volume](https://learn.microsoft.com/en-us/azure/azure-netapp-files/configure-cache-origin-volume)

*Details checked against Microsoft Learn on 22 December 2026.*
