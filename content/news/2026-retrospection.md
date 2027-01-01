---
title: "2026: New Versions Dropped"
date: 2027-01-01T00:00:00+00:00
draft: false
categories:
- News
- New Year
author: matyrobbrt
summary: "A retrospection on the past year (take four)"
---

Two thousand twenty... seven. Has a nice ring to it, doesn't it?  
It's been 365 days since we last did this, so I thought I should write another retrospective on the past year.

## A note on adoption
As Mojang [has announced](https://www.minecraft.net/en-us/article/minecraft-new-version-numbering-system) over a year ago, starting in 2026 Minecraft has a new versioning scheme.
As a result, they released four drops in 2026: 26.1, 26.2, 26.3 and 26.4. Of these four, the first received the most attention, though that was still lower than that of 1.21.1. This can probably be attributed to the various refactors of the past year, especially rendering-related ones, as the game has slowly migrated toward Vulkan by default.

That said, since Vulkan has finally become the default graphics backend, it is reasonable to assume that the rate of changes will "calm down", and there are signs that 26.4 or one of the first drops of 2027 will become more popular than the rest of the 26.x lifecycle.

As always, even though most of our efforts are focused on the latest Minecraft version, we will continue to honour our commitment to support every single version as long as there is demand.

## The Changes
While this year might have been less eventful as far as NeoForge goes, we have still made quite a few changes that are worth noting:

Let's start with the first version of the year, [26.1](../26.1release) (hotfixed up to 26.1.2):
- Added an API to register [custom `GameRuleType`s](https://github.com/neoforged/NeoForge/commit/bc01818bd1b37e966cc17994a88ddce3c759d911);
- Implemented a system that can be used to register [custom armour trims](https://github.com/neoforged/NeoForge/pull/3038);
- Added events for registering [custom cauldron interactions](https://github.com/neoforged/NeoForge/pull/2999);
- The Global Loot Modifier list file [has been removed](https://github.com/neoforged/NeoForge/pull/3061) in favour of per-modifier priorities;
- Added [an event](https://github.com/neoforged/NeoForge/pull/3167) that can be used to implement custom component click actions;
- Added an API to [retain reload listeners](https://github.com/neoforged/NeoForge/pull/3172) and attach them to the resource manager without needing to use static objects.

Moving on to 26.2:
- An API for registering [custom `FeatureRenderer`s](https://github.com/neoforged/NeoForge/pull/3199) has been implemented;
- Mods and datapacks can now grant or revoke the [`neoforge:gliding_flight` attribute](https://github.com/neoforged/NeoForge/pull/3192) to control a player's ability to fly similarly to an elytra;
- Item tooltips can now be [inserted precisely](https://github.com/neoforged/NeoForge/pull/3132) between vanilla and other component-sourced elements;
- Custom blocks can now [override `getRelocability`](https://github.com/neoforged/NeoForge/pull/3231) to declare whether they can be relocated from a given position. Mods that relocate blocks have to use this method;
- The mod list screen has been [overhauled](https://github.com/neoforged/NeoForge/pull/3073) to improve usability, and two properties have been added to the `neoforge.mods.toml` specification:
  - Under `[[mods]]`: `iconFile` as a path to a root resource or pack resource to a suitable icon. The icon is rendered as a 24px × 24px square. (Can also be specified at the top-level, like `logoFile`.)
  - At the top level: `licenseURL` as a link to the associated license.  
  
  The existing `logoFile` property has been renamed to `bannerFile`.
  Banners (`bannerFile`) and icons (`iconFile`) can be specified in any of three ways:
  - A plain path, such as `neoforged_icon.png`. This is interpreted as a root resource, under the root of the mod's JAR.
  - A pack ID and a path delimited by a `#`, such as `mod/neoforge#neoforged_icon.png`. This is interpreted as a root resource, under the root of the specified pack. (A mod JAR that contains `abc` has a pack ID of `mod/abc`; one that contains two mods `xyz` and `fgh` has a pack ID of `mod/xyz,fgh`.)
  - An identifier, such as `neoforge:textures/gui/bigsquirr.png`. This is interpreted as a pack resource, searched in the active resource packs.
- An API for [registering custom server management API methods](https://github.com/neoforged/NeoForge/pull/2647) has been added.

As for 26.3:
- With vanilla introducing `BlockTransformer` as a generic method of transforming blocks using items, we have added [two datamaps](https://github.com/neoforged/NeoForge/pull/3509) to facilitate easier customisation of transformers (`neoforge:transformables` and `neoforge:block_transform_appenders`);
- Advanced datamaps can now provide [client-side default values](https://github.com/neoforged/NeoForge/pull/3747) when the player connects to a vanilla server, and [opt out of tag-based attachment](https://github.com/neoforged/NeoForge/pull/3526);
- Implemented an API used to register [custom reloadable datapack registries](https://github.com/neoforged/NeoForge/pull/3527);
- The `/config` command [has been removed](https://github.com/neoforged/NeoForge/pull/3547) as players can use the configuration screen;
- The `SERVER` config type [has been renamed](https://github.com/neoforged/NeoForge/pull/3384) to `SYNCED` and the `COMMON` one to `LOCAL` to better reflect their lifecycle, and reduce confusion;
- The new [`neoforge:flammable` datamap](https://github.com/neoforged/NeoForge/pull/3608) can be used to control block flammability;
- Attachments can now be attached to ["game sessions"](https://github.com/neoforged/NeoForge/pull/3679) - either the `MinecraftServer` on the server side, or the `ClientPacketListener` on the client side.

And lastly, some of the changes made to 26.4 (hotfixed to 26.4.1), the last version of the 26.X lifecycle:
- The mod ID of vanilla data providers is now a [parameter of the `PackOutput`](https://github.com/neoforged/NeoForge/pull/3833) instead of a constructor argument, alongside a few other miscellaneous datagen API changes described in [this pull request](https://github.com/neoforged/NeoForge/pull/3775);
- A `DependentDeferredRegister`, a specialised `DeferredRegister` for client-only registries whose values depend on other registry entries (such as `ScreenConstructor`s).

### Mixin changes
Fabric's Mixin fork (which NeoForge also uses) has been improved in the last year, with two notable features:
- Mixins can now be used to add [new values to enums](https://github.com/FabricMC/Mixin/pull/199) that are not `IExtensibleEnum` (for those, you must use our enum extension feature), though this feature must be used carefully to ensure that the extended values do not reach vanilla switch cases that lack a fallback branch;
- Lambdas can now be [targeted more reliably](https://github.com/FabricMC/Mixin/pull/235) by method selectors.

## WhatAmIForgingUp
[WhatAmIForgingUp](https://github.com/NeoForged/WhatAmIForgingUp) (also known as, yes, WAIFU) is our tool that downloads and indexes every mod published to Modrinth and CurseForge to collect information about the classes and APIs they use. We use it to find the mods that will be affected by breaking changes we make and
to analyse the way our APIs are used. This year we have also released a [frontend](https://waifu.neoforged.net/) for it, which, while still a work in progress, contains various queries that you can run yourself. WAIFU tracks not only usages of NeoForge and vanilla classes, but also mod classes, meaning you can use it to find mods that
use your own APIs or mixin into your classes. Neat (😉), right?

We have rather ambitious plans for this project in 2027, including the possibility of automatically creating issue reports on the repositories of mods affected by breaking changes, so stay tuned for further announcements!

## Stonks! I mean, statistics.
Moving on to my favourite section of these blog posts, the statistics! You probably don't care about these numbers, but I do, so you'll have to read them anyway.

246 non-invalid issues have been opened in the past year, in the [NeoForge repository](https://github.com/NeoForged/NeoForge), while 181 issues have been closed as completed. 530 pull requests have been merged. That's around a pull request and a half per day, 10 per week and 44 per month. 348 of them were created by Maintainers, 82 by bots (these include Crowdin PRs, automated backport PRs and dependency updates), meaning that 19% of them were created by other contributors outside of our team.

As far as version numbers go, 26.1 accumulated 164 versions, while 26.3 had 119 and 26.2 only 95.

Next, let's take a look at how fast we've released initial versions for new Minecraft releases: NeoForge for 26.1 was released within 1 hour and 48 minutes, 26.1.1 within 55 minutes, 26.1.2 within 7 hours and 26 minutes, 26.2 within 31 minutes, 26.3 within 4 hours and 26 minutes, 26.4 within 48 minutes, and 26.4.1 within 4 hours and 21 minutes.

As for the Discord server: in the past 120 days, over 180000 messages have been sent in the server, and over 830 servers are following our announcement channels.

Moving on to Maven statistics: in 2026, our Maven repository served over 2.6 billion requests (85% more than in the previous year), totalling over 930 terabytes of traffic (142% more), averaging 2.5 terabytes per day. 42% of the requests came from Europe (compared to 47% in 2025), 40% from North America (compared to 38% in 2025), 11% from Asia, 5% from South America and 1% from Oceania, with the remainder coming from Africa. In terms of data centres, 15% of the requests were served from Moscow and another 15% from Los Angeles, 10% from Frankfurt, and 9% from Amsterdam.

Traffic peaked in December, when we served 124 terabytes worth of files, with requests also peaking in the same month at 350 million. The file that used the most bandwidth remains (for the third year in a row) the 1.21.1 [NeoForm](https://github.com/neoforged/neoform) artifact (which is used by all installations of NeoForge, in both production and development environments), having been requested over 12 million times and accounting for 16 terabytes (1.7%) of the total traffic.

And finally, one more person has joined our team in 2026.

# Have a Holly Jolly Year!
Here we find ourselves, wishing 2027 a warm welcome. The past year has certainly brought significant changes to the modded community, and we're eagerly looking forward to what's to come.

On behalf of the entire NeoForge team and community, I'd like to extend our heartfelt thanks to everyone who has contributed to our projects over the past year. As always, we encourage everyone to join our [Discord server](https://discord.neoforged.net) to ask questions and share their projects and ideas. And if you'd like to see an area of the game documented, feel free to open an issue on the [dedicated repository](https://github.com/neoforged/Documentation).

At its core, this project is run by volunteers motivated by the support of our community. Your encouragement and trust are what keep us going, and we couldn't have made it this far without you.

Happy 2027, everyone, and as always, **happy porting**! 🎉
