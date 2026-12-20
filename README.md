Download Aura RTP Plugin from these trusted hosts!

[![Modrinth Version](https://img.shields.io/modrinth/v/aurartp?style=flat-square&logo=modrinth&label=Modrinth)](https://modrinth.com/plugin/aurartp) [![Hangar](https://img.shields.io/badge/Hangar-Aurartp-blue?style=flat-square&logo=paperMC&logoColor=white)](https://hangar.papermc.io/oneeyebear/Aurartp)


# <center>AuraRTP</center>
<br>

**AuraRTP** Not just another Random Teleportation Plugin. AuraRTP helps your players explore the world while protecting your server from lag caused by world generation when using other RTP solutions. AuraRTP targets use on Paper servers and features pre-generated RTP destinations so a player teleporting doesn't have to generate the surrounding world when they teleport, reducing the demand on your server.
<br>

<p align="center">
  <b>Check out my comprehensive Quality of Life plugin — perfect for your server.</b><br><br>
  <a href="https://modrinth.com/plugin/auraserverqol">
    <img src="https://img.shields.io/badge/Also%20by%20OneEyeBear-AuraServerQoL-1bd96a?style=for-the-badge" alt="Also by OneEyeBear: AuraServerQoL">
  </a>
</p>

<details>
<summary><b>Optional Integrations</b></summary>

  | <center>Vault</center> | <center>WorldGuard</center> | <center>GriefPrevention</center> | <center>Geyser-Floodgate</center> |
| :--- | :--- | :--- | :--- |

</details>

<p align="center">
  Please report any found bugs on GitHub or Discord!<br><br>
  <a href="https://github.com/oneeyebear90/AuraRTP/issues">
    <img src="https://img.shields.io/github/issues/oneeyebear90/AuraRTP?style=for-the-badge&logo=github" alt="GitHub Issues">
  </a>
  &nbsp;&nbsp;
  <a href="https://discord.gg/XmVXXzZ42u">
    <img src="https://img.shields.io/badge/Discord-Join%20Server-4E9F6E?style=for-the-badge&logo=discord&logoColor=white" alt="Discord">
  </a>
</p>

## 🚀 Why Download AuraRTP?

- **Instant, Pre-Generated Teleports:** Safe destinations are found, safety-checked, and pre-generated ahead of time, then stored in SQLite. A teleport never waits on a coordinate search or safety scan, and the land around the player is already built when they arrive.
- **Optional Teleportation Restrictions:** Configure player cooldowns and command embargoes to prevent players from frequently triggering RTP. Embargoes force players to explore the RTP destination and not just teleport hop. Reducing stress on your server.
- **Optimized for Paper & Async Performance:** Background tasks perform coordinate selection, biome blacklisting, and safety checks asynchronously, with smart idle refills that trigger when when there are no players online.

## <center>🌟 AuraRTP Features</center>

#### _**Customize Teleport Distance and Origin**_

Dimension-specific configuration allows you to specify minimum and maximum teleport distance per world as well as setting a specific Origin location so the minimum and maximum distance is relative to the specified origin location rather than just x 0 z 0 like regular RTP plugins.

<details open>
<summary><b>Calculate Safe Max Distance per world</b></summary>

If you want to use the MAX distance in each world for your teleports. While standing in the correct world use command /worldborder get

Take the output number and divide it by 2, then subtract 10,000 to get a safe maximum distance to use that gives a buffer between the max distance and the world border. 

Furthermore, for Nether coordinates it is best practice to divide your number by 8 to ensure that portals still link cleanly to the overworld.

Config file is preconfigured for the MAX distances using standard vanilla world borders.

</details>

#### _**Bedrock Geyser-Floodgate Support**_

The config allows for supporting Bedrock players if your server uses crossplay. This creates separate databases with safe distances for players connecting through geyser-floodgate. Otherwise these players tend to freeze and face world rendering issues when distances from 0, 0 become too large. Typically over 4,000,000 blocks from 0. Our safe distace RTP hard caps bedrock players to 3,000,000 blocks max to ensure a good experience while still letting them travel far distances. The settings are adjustable in the config file per world for these players as well.

#### _**Physical World Triggers**_

Allow players to trigger random teleports simply by right-clicking designated buttons/blocks placed in the world (such as at server spawn).

#### _**Custom World Support**_

Config file allows for adding worlds, enabling/disabling rtp in specific worlds, and supports custom naming if your world doesn't follow the standard Minecraft naming conventions.

#### _**Circular & Square Distance Shapes**_

Choose per world whether destinations spread across a circle or a square. Square matches the vanilla world border, and circle suits circular border plugins. The vanilla world border is always enforced. When using a border plugin, set MaxDist inside that border.

#### _**Biome Blacklisting**_

Allows for blocking generated coordinates to specific biomes.

#### _**Claim Protection Integration**_

Automatically checks coordinates against popular claim plugins like **WorldGuard** and **GriefPrevention**, ensuring players never teleport inside protected player claims or server regions. 

#### _**Command Embargo & Escape Blocking**_

Prevents players from immediately returning to spawn or home using commands like `/home`, `/spawn`, `/back`, or `/tpa` for a configurable duration after teleporting. While allowing players to still group up at the RTP location using commands like `/tpahere`. Blocked and allowed commands are adjustable in the config. The embargo covers commands only; it does not block ender pearls, portals or respawning.

#### _**Economy & XP Level Costs**_

Optionally charge players Vault economy currency or XP levels to perform random teleports.

---

#### **Note:** 
Command triggered RTP permissions are false by default. You must give permission for players to use commands to trigger RTP.

Custom worlds defined in the config file will require adding the permission using the main world key from the config (not "worldname"). The plugin will add the worlds as valid permissions dynamically after being added to the config. See the section below.

<details open>
<summary><b>📋 Permissions & Commands</b></summary>

| Command / Trigger | Permission | Description | Default State |
| :--- | :--- | :--- | :--- |
| *Physical Trigger (Button)* | `aurartp.rtp.use` | Allows players to right-click configured physical triggers to RTP. | `true` |
| `/aurartp` (alias `/artp`) | `aurartp.rtp.random` | Randomly teleport to any enabled world. | `false` |
| `/aurartp <world>` | `aurartp.rtp.<world>` | Teleport to a specific enabled world from `config.yml` (e.g., `overworld`, `nether`, `end`, or custom world keys). | `false` |
| `/aurartp reload` | `aurartp.admin` | Reload configuration files and coordinate queues. | `op` |
| `/aurartp update` | `aurartp.admin` | Perform an on-demand Modrinth update check. | `op` |
| `/aurartp queue <status\|fill\|clear>` | `aurartp.admin` | Monitor queue sizes, trigger manual fills, or clear world queues. | `op` |
| `/aurartp unembargo <player>` | `aurartp.admin` | Clear an active command embargo for a player. | `op` |

</details>

<details>
<summary><b>⚙️ Current config.yml</b></summary>

[Updated config.yml Reference](https://www.oneeyebear.net/artp-config)

</details>

<details>
<summary><b>😵‍💫 Troubleshooting</b></summary>

### First Install & Queue Generation

* **Expected Behavior:**
  * After all worlds finish loading, **AuraRTP** creates its SQLite databases and waits a brief delay to ensure every world is ready.
  * The queue fill process will then begin logging progress in the server console as safe coordinates are generated and saved for each enabled world.
  * With default settings (`MaxQueue: 15`), the first fill generates 15 locations per world (plus 15 per world for Bedrock if Floodgate is installed). Progress is logged for every location.
  * With default settings, initial generation takes roughly **15–30 seconds** to complete across standard worlds.

* **Queue Stuck at `0/15` (No Generation Progress):**
  * **Cause:** The `WorldName` entries in `config.yml` do not match your server's actual Bukkit/Paper world folder names (for example, using `overworld` from the F3 screen instead of `world`).
  * **How to Fix:**
    1. **Check your exact world names:** Check the console. AuraRTP logs a warning with the exact loaded world name when a `WorldName` doesn't match.
      * Additional check - Do not enter the command but type `/world ` (with a space afterward) in-game (if supported by your server/world plugin) to view the tab-complete list of loaded worlds. Make note of the names in the list.
    2. **Update `config.yml`:** Open `plugins/AuraRTP/config.yml` and set each `WorldName` under `AuraRTP.Worlds` (and `PhysicalTriggers`) to match those exact names.
    3. **Reset the queue databases:** Stop the server, delete the `plugins/AuraRTP/queues` folder so stale entries are cleared, and start the server again.

</details>
