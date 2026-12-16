<p align="center">
  <a href="https://discord.gg/EV99bgAFqb"><img src="https://img.shields.io/badge/Discord-Join_Community-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Join Discord"></a>
  <a href="https://modrinth.com/mod/fabric-api"><img src="https://img.shields.io/badge/Requires-Fabric_API-blue?style=for-the-badge&logo=fabric" alt="Requires Fabric API"></a>
  <a href="https://modrinth.com/mod/dasik-library"><img src="https://img.shields.io/badge/Requires-Dasik_Library-purple?style=for-the-badge&logo=modrinth" alt="Requires Dasik Library"></a>
  <img src="https://img.shields.io/badge/Environment-Client_%26_Server-success?style=for-the-badge" alt="Client and Server">
  <img src="https://img.shields.io/badge/Language-Java_25-orange?style=for-the-badge&logo=java" alt="Java 25">
  <a href="https://rifaditya.github.io/DSRL/license.html"><img src="https://img.shields.io/badge/License-DSRL_v1.0-green?style=for-the-badge" alt="License DSRL v1.0"></a>
  <img src="https://img.shields.io/badge/Minecraft-26.1%20|%2026.2%20|%2026.3-brightgreen?style=for-the-badge" alt="Minecraft 26.1 to 26.3">
</p>

# Ladder Speed

> **"Responsive ladder climbing, sprint boost scaling, and look-down snap descent controlled via native GameRules."**

Tall mine shafts and base towers feel tedious when vanilla locks every climb and descent to one slow vertical pace.

**Ladder Speed** intercepts `LivingEntity` climbable velocity and friction handlers so you can tune upward climb speed, add an automatic sprint multiplier while climbing, scale normal descent speed, and enable fast snap-descent simply by looking down sharply.

Part of the **Instant Gratification Collection** — mods that remove tedious friction from everyday gameplay.

> [!NOTE]
> **1 Jar 1 Version Policy & Dependencies:**
> - **1 Jar 1 Version Policy:** I build **1 dedicated JAR for each Minecraft version** (`26.1`, `26.2`, `26.3`). Download the exact build matching your Minecraft version.
> - **Required Dependencies:** Requires **[Fabric API](https://modrinth.com/mod/fabric-api)** and **[Dasik Library](https://modrinth.com/mod/dasik-library)**.
> - **Smooth Climb Kinematics:** Hooks both `handleOnClimbable` and `handleRelativeFrictionAndCalculateMovement` (`LivingEntityMixin`) for responsive climbing on ladders and climbable blocks.

---

## Features

### Sprint-Aware Upward Scaling (`ClimbingLogic`)
- Scales vertical climbing speed using `ladderspeed.climb_speed` (`100` = vanilla `1.0x`, tunable from `10%` to `1000%`).
- Automatically applies `ladderspeed.sprint_multiplier` (default `150` = `1.5x`) whenever the climbing entity holds Sprint, boosting upward traversal without affecting horizontal movement.

### Snap-Descend & Sneak Cling Control
- **Look-Down Snap Descend:** When `ladderspeed.snap_descend` is enabled (`true` by default), looking down sharply (`pitch > 45` degrees) while not sneaking accelerates downward slide velocity smoothly (`-0.4` vertical velocity).
- **Controlled Standard Descent:** Otherwise scales normal downward speed cleanly by `ladderspeed.descend_speed` (`100` = `1.0x`, range `10%`–`1000%`), while holding Sneak stops sliding as in vanilla.

---

## Configuration (4 Native GameRules)

| GameRule Key | Type | Default | Range | Description |
| :--- | :--- | :---: | :---: | :--- |
| `ladderspeed.climb_speed` | Integer | `100` | `10` – `1000` | Percentage multiplier for upward climb speed (`100` = `1.0x`) |
| `ladderspeed.sprint_multiplier` | Integer | `150` | `10` – `1000` | Additional percentage multiplier while sprinting (`150` = `1.5x`) |
| `ladderspeed.descend_speed` | Integer | `100` | `10` – `1000` | Percentage multiplier for normal downward ladder speed (`100` = `1.0x`) |
| `ladderspeed.snap_descend` | Boolean | `true` | `true` / `false` | Accelerates ladder descent when looking downward (`> 45` deg) without sneaking |

---

## Compatibility & Supported Anchors

| Dimension | Status |
| :--- | :--- |
| **Singleplayer & Multiplayer** | Shared server/client climbing kinematics |
| **MC `26.1` (`26.1-snapshot-10+`)** | Supported (`1.0.0+26.1`, Java `25`, Dasik Library `>=1.6.9`) |
| **MC `26.2`** | Supported (`1.0.0+26.2`, Java `25`, Dasik Library `>=1.8.39`) |
| **MC `26.3`** | Supported (`1.0.0+build.1+26.3`, Java `25`, Dasik Library `>=1.9.2`) |

---

## Install Instructions

1. Install Fabric Loader, **[Fabric API](https://modrinth.com/mod/fabric-api)**, and **[Dasik Library](https://modrinth.com/mod/dasik-library)**.
2. Place the **Ladder Speed** JAR matching your Minecraft version inside `.minecraft/mods`.
3. Configure speeds live via **Edit Game Rules** (`ladderspeed.*`) or `/gamerule`.

---

## Support & Credits

<p align="center">
  <a href="https://ko-fi.com/dasikigaijin/tip"><img src="https://img.shields.io/badge/Ko--fi-Support%20Me-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Ko-fi"></a>
  <a href="https://sociabuzz.com/dasikigaijin/tribe"><img src="https://img.shields.io/badge/SocioBuzz-Local_Support-7BB32E?style=for-the-badge" alt="SocioBuzz"></a>
  <a href="https://saweria.co/DasikIgaijinn"><img src="https://img.shields.io/badge/Saweria-Local_Support-FFA500?style=for-the-badge" alt="Saweria"></a>
</p>

> [!NOTE]
> **Indonesian Users:** SocioBuzz and Saweria support local payment methods (Gopay, OVO, Dana, etc.) if you want to support me without using PayPal or Ko-fi.

| Role | Author / Link |
| :--- | :--- |
| **Creator / Author** | **Dasik** (Rifaditya) |
| **Community** | [Official Discord](https://discord.gg/EV99bgAFqb) |
| **Collection** | Instant Gratification Collection |
| **License** | [Dasik Source-on-Request License (DSRL v1.0)](https://rifaditya.github.io/DSRL/license.html) |
| **Source & Issues** | [GitHub Repository](https://github.com/Rifaditya/Instant-Gratification-ladder-speed) |
| **Documentation** | [Official Studio Docs](https://dasik-mc-studio.pages.dev/instant-gratification-ladder-speed/) |

> [!IMPORTANT]
> **Modpack Permissions & Distribution:**<br>
> You are welcome to include this mod in any modpack on active official platforms. However, the mod file must be downloaded directly through official distribution channels (**Modrinth** or **CurseForge**). Re-uploading, mirroring, or redistributing the original mod JAR to third-party mirror sites, scraper portals, or unauthorized launchers is prohibited.
> <br><br>
> **License & Fork Guidelines (DSRL v1.0):**<br>
> This project is licensed under [**DSRL v1.0**](https://rifaditya.github.io/DSRL/license.html). Substantial forks or community ports must credit Dasik (Rifaditya), remain under **DSRL v1.0**, and use a distinct name, ID, and icon.<br>
> **Zero-change 1:1 re-uploads or clone forks without meaningful functional changes are not permitted.**

---

<p align="center">
  <strong>Made for the Minecraft community</strong><br>
  <em>Part of the Instant Gratification Collection</em><br>
  <em>Description last updated: December 16, 2026</em>
</p>