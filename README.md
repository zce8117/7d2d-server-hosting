# 7 days to die server hosting: Is 7d2d.net Worth It, Which Plan Fits, and What to Know Before You Pay

If you want a server that is online when your friends are not, **7d2d.net is a strong value on paper, with an unusually good set of 7 Days to Die-specific tools—but its mixed customer reviews mean you should not buy blindly.** For most groups, its **M plan at $9.99 per month** is the sensible starting point: 16 slots, a 10K maximum world size, higher CPU priority than the S plan, and access to several features the cheapest plan does not emphasize.

The two catches are straightforward. First, crossplay with consoles still means **no mods, anti-cheat enabled, no more than 8 players, and a map no larger than 8K**. Second, 7d2d.net’s public customer feedback is far less reassuring than its own product pages. A small Trustpilot profile showed **2.4/5 from 13 reviews**, with complaints about support, the interface, and cancellation. You should weigh those carefully, test early, and use the two-day money-back window if something is not working.

I earn a commission if you buy through my links, at no additional cost to you. I am recommending the M plan for most people rather than pushing everyone toward XL because that is where the features, world-size limit, and price make sense. If a cheaper or non-modded host suits you better, I have said so below.

## 7d2d.net plans and prices

All four plans are listed with **monthly billing**, automatic or scheduled backups depending on the plan page, console access, and the custom control panel. The provider describes RAM and disk as not having hard caps on its hosting page; that should not be read as a guarantee of unlimited dedicated resources. CPU priority is explicitly tiered, and world-size limits are explicit.

| Plan | Price and billing cycle | Recommended players / maximum world | Key differences | Buy |
| --- | ---: | --- | --- | --- |
| **S** | **$5.99/month** | Up to **8 players** / **6K** world | Support Tier 4; CPU Priority 4. Cheapest way to try the panel or run a small vanilla world. | [ Buy or configure the S plan on 7d2d.net](https://7d2d.net?fpr=li-878011) |
| **M** | **$9.99/month** | Up to **16 players** / **10K** world | Support Tier 3; CPU Priority 3. Better fit for larger maps and Darkness Falls; several panel features start at M. | [ Get the M plan, the best-value starting point for most groups](https://7d2d.net?fpr=li-878011) |
| **L** | **$17.99/month** | Up to **32 players** / **12K** world | Support Tier 2; CPU Priority 2. The provider also lists server-side PROJECT Z installation from this tier upward. | [ Order the L plan for a larger modded community](https://7d2d.net?fpr=li-878011) |
| **XL** | **$29.99/month** | Up to **64 players** / **16K** world | Support Tier 1; CPU Priority 1. Intended for large communities, not ordinary eight-person co-op. | [ Order XL for a large PC community](https://7d2d.net?fpr=li-878011) |

The provider states that prices are final gross prices, with VAT included where applicable. Still, check the currency, tax treatment, and total on the checkout screen before paying, especially if you are ordering from outside the United States.

## Which plan should you actually buy?

**Choose S only when your plans are genuinely small.** Eight players on Navezgane or a 6K random world is its natural use case. It is also a reasonable way to evaluate the panel and support for two days. It becomes a false economy if you already know you want Darkness Falls, a 10K map, or a growing group: upgrading costs more than starting on M, and S is positioned below the recommended tier for heavier overhauls.

**Choose M for most paid-hosting buyers.** At $9.99, it costs $4 more per month than S while doubling the advertised slot count and increasing maximum world size from 6K to 10K. You also move from CPU Priority 4 to Priority 3 and Support Tier 4 to Tier 3. The provider recommends M or higher for Darkness Falls.

M also unlocks several practical features mentioned in the control-panel documentation, including uploading custom worlds, the certified Mod Manager options, and the one-click server-side Vanilla Plus installation. Its crossplay/configuration “Doctor” includes **30 diagnostic credits per month**, compared with 75 on XL; the credits scale by plan and should not be confused with unlimited diagnostics.

**Choose L when concurrent players or map size are the constraint, not because you want a famous overhaul.** L gives you 32 slots, a 12K maximum world, and CPU Priority 2. A six-person group running Darkness Falls generally does not need 32 slots; M may be enough if its memory behavior and CPU performance hold up in your actual world.

**Choose XL for a large PC community that will use the capacity.** The 64-slot limit does **not** apply to console crossplay. If your real group is eight people, paying three times the M price for XL rarely solves a mod compatibility problem or a badly configured world.

You can start with the recommended option here: [👉 Open 7d2d.net and choose the plan that matches your map and modpack](https://7d2d.net?fpr=li-878011).

## What the 7d2d.net panel does better than a generic game panel

The most persuasive part of 7d2d.net is not the slot count. It is how much of the game-specific administration has been built into the browser interface.

You can edit `serverconfig.xml` options through a settings editor rather than hunting through raw XML. Preset ranges are intended to prevent values that crash or corrupt saves. The panel covers loot, XP, horde nights, difficulty, PvE/PvP rules, passwords, whitelists, bans, and admin permission levels.

For files and saves, you get a browser file manager with zip-aware uploads, plus FTP access. That matters when importing an existing world or moving a large overhaul. Backups and versioned rollback options provide a way back if a mod update goes badly. You should still download a copy of an important world before a major branch or overhaul change; “backups included” is not a substitute for owning a copy.

Other useful inclusions on the provider’s current feature list are:

- A world generator for creating a new random world in the panel.
- Map upload support, including custom worlds and worlds made with tools such as RWG or Teragon.
- A 3D world map viewer with live player positions.
- Real-time console output, queued commands, restarts, and optional Telnet access.
- Scheduled restarts, backups, and maintenance commands.
- Steam/whitelist synchronization and admin permission controls.
- RCON and file access for more advanced workflows.
- A Discord self-service bot for starting, stopping, and restarting a server and checking status, using time-limited access codes when sharing control.
- A private Discord support option and email support.
- Public directory listing if you want strangers to find the server, or a private server if you do not.

These features are especially useful if you do not want to spend your evenings maintaining Linux services. They are less valuable if you already enjoy full root-level control and want to automate everything yourself.

## Mods: one-click installation does not remove version compatibility

7d2d.net advertises one-click or curated support for packs including **Darkness Falls, War3zuk, Asylum, and Undead Legacy**. Its control-panel pages also list **Rebirth, PROJECT Z, and Vanilla Plus**, with some availability depending on the plan. Pack versions are described as pinned so the server build matches the pack build.

That pinning is helpful, but you need to understand what it protects against. A version-pinned pack can still pin you to an **older game branch**. It does not mean every overhaul runs on the latest stable release.

Compatibility guidance from another current host illustrates the issue clearly: it associates **Darkness Falls and Ravenhearst with V1.4**, and **War3zuk and Undead Legacy with V2.6**, while describing its then-current stable build as V3.3. Those mappings can change as modders update their work, so check the exact pack version offered by 7d2d.net before ordering. The provider’s own hosting material separately refers to 7 Days to Die 3.5 and earlier versions, which is another reason to verify the branch in the order or panel flow rather than assuming “latest stable” and “one-click overhaul” are the same thing.

Three rules will save you from lost evenings:

1. **Decide on the modpack before generating your permanent world.** Saves from different game versions are not reliably interchangeable. Switching branches can require a fresh world.
2. **Expect overhaul players to install matching files.** For heavy, code-based mods, every player generally needs the correct client-side files as well. XML-only modlets are different and can often be distributed by the server, but they are not the same thing as Darkness Falls.
3. **Back up before changing branches, packs, or maps.** Keep the old save even if the panel starts a new one.

### Mods and crossplay are a choice, not a feature combination

Crossplay is useful for a mixed Steam, Xbox, PlayStation, or Game Pass group, depending on the exact platform support and version. But the game imposes restrictive conditions:

- Anti-cheat, commonly referred to as **EAC**, must be on.
- Use vanilla files; overhaul mods are not an option.
- Keep the server to **at most 8 players**.
- Keep the world at **8K or smaller**—8192 is the figure stated by Host Havoc’s compatibility instructions.
- Console clients cannot load PC overhaul mods.

A server running Darkness Falls is therefore a **PC-oriented modded server**, not a crossplay server. If your group includes console players and you also want overhauls, no host can make both work simultaneously under these game restrictions. Decide which group you are building for before paying.

## RAM, CPU priority, and the “uncapped” wording

The cleanest public guidance on memory comes from Hythost’s official hosting page:

- **6 GB RAM** can handle eight survivors on a 6K random map or Navezgane.
- **8 GB** is more appropriate for an 8K map, a modlet pack, or a larger group.
- **12–16 GB** is the range it recommends for overhaul mods such as Darkness Falls and 10K maps.

Map size and mods can consume more memory than simply adding a few players. Memory use also tends to grow during long sessions, which is why scheduled restarts are included in sensible server maintenance.

7d2d.net does not give a fixed RAM figure beside each S, M, L, and XL plan on the plan table. Instead, it advertises no hard RAM/disk caps and differentiates plans with CPU Priority and Support Tier. That is not automatically bad, but it means **you cannot use the table to compare guaranteed memory allocation directly with a fixed-RAM plan**.

For blood moons and large bases, processor performance matters alongside memory. The world lives in memory and horde simulation can be CPU-bound; the self-hosting guidance recommends a fast quad-core at roughly **3.2GHz or higher** and **8–16GB RAM**, with more for packs such as Darkness Falls. No GPU is needed.

My practical interpretation is simple: buy M for an overhaul rather than S, test your map under real load, and use scheduled restarts. If you see sustained lag, do not immediately double your player slots. Check whether the problem appears during horde nights, when exploring a larger generated area, or only after many days of uptime. Those patterns point to different fixes.

## The customer-review problem you should not ignore

7d2d.net’s own pages feature positive customer quotations about fast startup, fair pricing, and helpful support. Its hosting page also reproduces a positive Trustpilot review summary. Those statements do not line up comfortably with the independent Trustpilot profile captured for this research.

That profile showed:

- **2.4 out of 5**
- **13 reviews**
- A small sample, but with several detailed negative accounts rather than only one-word ratings

The specific complaints are more useful than the average score. Reviewers described:

- A cluttered control-panel layout, with familiar controls hidden in menus.
- Server lag and difficulty getting useful support answers.
- Slow or inconsistent communication.
- Difficulty cancelling without contacting support, alongside allegations that billing continued after an attempted cancellation.
- Refund disputes and frustration with email-based support.

An older Reddit discussion from 2022 similarly mixed “legitimate but not good quality” comments with complaints about lag, downtime, support, and refunds. Some of those posts are old, and anecdotes from 2022 or 2024 cannot establish how every server performs now. They do justify caution.

There are no equivalent verified complaints in the material establishing that these problems affect all customers. Equally, positive reviews selected by the company cannot establish that support and cancellation will be smooth for you.

The sensible response is not necessarily “never buy.” It is **buy in a way that limits your exposure**:

1. Order monthly for the first term rather than committing to a long prepayment.
2. Before buying, contact support by email or Discord with one specific question about your chosen modpack and game branch. Measure how clearly and quickly they answer.
3. Save screenshots or copies of the refund terms, plan description, and billing confirmation.
4. Ask support directly how cancellation works and whether it can be completed from the account without a support request.
5. Set a reminder well before renewal. Do not rely on remembering the renewal date.
6. Use the advertised **two-day money-back window on new orders** as a test period, not merely a refund policy you hope never to need.

During those first two days, generate or upload the map you intend to use, install the pack, connect with your group, and test a busy session. A server that only looks fine while empty has not passed the test.

[👉 Try a monthly plan from 7d2d.net and use the initial two-day window to test your real workload](https://7d2d.net?fpr=li-878011).

## How 7d2d.net compares with other paid options

Competitors are included for information only. Their prices are the prices displayed on their official pages and can change.

| Option | Public starting point and approach | Choose it instead when… | What 7d2d.net offers that may suit you better |
| --- | --- | --- | --- |
| **Host Havoc** | **$10/month for 8 slots** in the displayed configuration; selectable range from 8 to 64 slots, 14 locations, modified TCAdmin panel, one-click installers for major overhauls | You prefer a conventional game-hosting panel, broader location selection, or a provider whose public crossplay and mod instructions are unusually explicit | Lower entry price, higher slot counts at similar prices on paper, and a more game-specific panel with world tools and automation |
| **Hythost** | Starts at **€7.14/month** for 6GB DDR4 RAM, 40GB NVMe, and a plan aimed at eight vanilla survivors on a 6K map | You want fixed, clearly published RAM amounts and explicit old-version choices for specific overhauls | More slots per dollar on its plan table and stronger built-in map/world management features |
| **Terabit.io** | Prices resources—CPU threads, RAM, and NVMe—rather than relying only on slots; presets run from 4GB to 16GB RAM | Dedicated CPU threads, detailed resource transparency, snapshots, firewall tools, and strong DDoS mitigation matter more to you than getting the lowest slot price | Simpler plan selection and a panel centered on 7D2D settings, maps, and curated modpacks |
| **OVHcloud VPS** | VPS-1 starts at **$4.54/month** with 2 vCores, 4GB RAM, and 40GB NVMe; VPS-2 is **$8.50/month** with 4 vCores, 8GB RAM, and 75GB NVMe | You want root access and are comfortable installing, securing, updating, and backing up the server yourself | A purpose-built panel, game-specific settings, modpack tools, and much less administration work |

Host Havoc is particularly hard to dismiss for an eight-slot crossplay server. Its displayed entry price is essentially the same as 7d2d.net’s M plan, which provides 16 slots on paper, so the decision comes down to trust in the panel, support, fixed resources, and features—not raw slot count.

Hythost is easier to size because it tells you exactly how much RAM you get and how it maps that memory to maps and mods. Its prices are in euros, so US buyers should also consider conversion costs. It explicitly lists V1.4 and V2.6 for older overhaul packs, which is valuable if branch clarity is your top priority.

Terabit’s published preset table lists **4GB/8GB/12GB/16GB RAM** and **2/3/4/6 threads** for its Small Horde, Survivor Group, Community, and Large Community presets. It also advertises dedicated CPU threads, scheduled snapshots, full file access, and 24/7 human support. If your community has repeatedly suffered from noisy-neighbor slowdowns, that resource model deserves consideration even if the plan is less slot-focused.

## Is a cheap VPS or self-hosting better?

Self-hosting is cheapest only when your time has little value and you already have a suitable machine. 7 Days to Die provides a free headless dedicated server through **Steam App ID 294420**. It does not need a GPU. On Windows, the cited prerequisite is the Visual C++ 2022 redistributable.

The basic installation uses SteamCMD:

text
steamcmd +login anonymous +app_update 294420 validate +quit


You then edit `serverconfig.xml`, including `ServerName`, `ServerPassword`, `ServerPort`, `ServerMaxPlayerCount`, and `GameWorld` or `WorldGenSeed`. The default port is `26900`. Forward TCP/UDP 26900 and UDP 26901–26903 through your router and firewall. Mods go into the `Mods` folder on the server, with manual client-side handling where required. Keep the process running as a Windows service or inside screen/tmux on Linux.

After that, you own every update, branch mismatch, backup, crash restart, and DDoS exposure. A $5.99–$9.99 monthly plan is easy to justify if it prevents even one night of troubleshooting. It is a poor deal if the provider’s support cannot help when something goes wrong—which is why the early support test matters.

With OVH or another general VPS, you gain root access and avoid some game-hosting platform restrictions, but the lower starting price does not buy a turnkey 7D2D experience. Its smallest VPS also has only 4GB RAM, which is not a comfortable match for the 6GB baseline guidance for an eight-player 6K world.

## Before you click buy: a five-minute configuration checklist

1. **Pick your network model:** console crossplay or PC mods. If crossplay, stay vanilla, EAC on, eight players or fewer, and 8K or smaller.
2. **Pick the map:** Navezgane, 6K, 8K, or 10K. Do not choose a large random map merely because the plan allows it.
3. **Pick the branch:** current stable, experimental, or the specific older branch required by your pack. Confirm that clients run the same build.
4. **Choose a nearby location:** 7d2d.net lists locations in Canada, US East, US West, the UK, France, and Australia. Geographic proximity generally helps latency during combat and building, though it cannot fix an overloaded CPU.
5. **Set a restart schedule and test backups:** schedule restarts during a quiet period and verify that you can restore a save.
6. **Configure admin access:** add Steam/EOS IDs and appropriate permission levels, set a password if the world is private, and do not give every player admin rights.
7. **Join by IP and port:** use the address shown in your panel or the game’s server list, and make sure the game version matches. A version mismatch can look like a broken server when it is simply a branch difference.

If you are ready to order, the balanced default is still **M at $9.99/month**: [👉 Buy the M plan on 7d2d.net for a 16-slot, 10K-world setup](https://7d2d.net?fpr=li-878011). Choose S for a small vanilla trial, L or XL only when player capacity and world size justify them, and spend the first 48 hours testing the things that matter—your actual modpack, blood-moon load, support response, and cancellation process.
