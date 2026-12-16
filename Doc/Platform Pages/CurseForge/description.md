<p align="center">
  <a href="https://discord.gg/EV99bgAFqb"><img src="https://img.shields.io/badge/Discord-Join_Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="Join Discord"></a>
  <a href="https://modrinth.com/mod/fabric-api"><img src="https://img.shields.io/badge/Requires-Fabric_API-blue?style=for-the-badge&amp;logo=fabric" alt="Requires Fabric API"></a>
  <a href="https://modrinth.com/mod/dasik-library"><img src="https://img.shields.io/badge/Requires-Dasik_Library-purple?style=for-the-badge&amp;logo=modrinth" alt="Requires Dasik Library"></a>
  <img src="https://img.shields.io/badge/Environment-Client_%26_Server-success?style=for-the-badge" alt="Client and Server">
  <img src="https://img.shields.io/badge/Language-Java_25-orange?style=for-the-badge&amp;logo=java" alt="Java 25">
  <a href="https://rifaditya.github.io/DSRL/license.html"><img src="https://img.shields.io/badge/License-DSRL_v1.0-green?style=for-the-badge" alt="License DSRL v1.0"></a>
  <img src="https://img.shields.io/badge/Minecraft-26.1%20|%2026.2%20|%2026.3-brightgreen?style=for-the-badge" alt="Minecraft 26.1 to 26.3">
</p>
<h2>Ladder Speed</h2>
<blockquote><p><strong>"Responsive ladder climbing, sprint boost scaling, and look-down snap descent controlled via native GameRules."</strong></p></blockquote>
<p>Tall mine shafts and base towers feel tedious when vanilla locks every climb and descent to one slow vertical pace.</p>
<p><strong>Ladder Speed</strong> intercepts <code>LivingEntity</code> climbable velocity and friction handlers so you can tune upward climb speed, add an automatic sprint multiplier while climbing, scale normal descent speed, and enable fast snap-descent simply by looking down sharply.</p>
<p>Part of the <strong>Instant Gratification Collection</strong> — mods that remove tedious friction from everyday gameplay.</p>
<blockquote><p><strong>1 Jar 1 Version Policy &amp; Dependencies:</strong> - <strong>1 Jar 1 Version Policy:</strong> I build <strong>1 dedicated JAR for each Minecraft version</strong> (<code>26.1</code>, <code>26.2</code>, <code>26.3</code>). Download the exact build matching your Minecraft version. - <strong>Required Dependencies:</strong> Requires <strong><a href="https://modrinth.com/mod/fabric-api">Fabric API</a></strong> and <strong><a href="https://modrinth.com/mod/dasik-library">Dasik Library</a></strong>. - <strong>Smooth Climb Kinematics:</strong> Hooks both <code>handleOnClimbable</code> and <code>handleRelativeFrictionAndCalculateMovement</code> (<code>LivingEntityMixin</code>) for responsive climbing on ladders and climbable blocks.</p></blockquote>
<hr>
<h2>Features</h2>
<h3>Sprint-Aware Upward Scaling (<code>ClimbingLogic</code>)</h3>
<ul>
  <li>Scales vertical climbing speed using <code>ladderspeed.climb_speed</code> (<code>100</code> = vanilla <code>1.0x</code>, tunable from <code>10%</code> to <code>1000%</code>).</li>
  <li>Automatically applies <code>ladderspeed.sprint_multiplier</code> (default <code>150</code> = <code>1.5x</code>) whenever the climbing entity holds Sprint, boosting upward traversal without affecting horizontal movement.</li>
</ul>
<h3>Snap-Descend &amp; Sneak Cling Control</h3>
<ul>
  <li><strong>Look-Down Snap Descend:</strong> When <code>ladderspeed.snap_descend</code> is enabled (<code>true</code> by default), looking down sharply (<code>pitch > 45</code> degrees) while not sneaking accelerates downward slide velocity smoothly (<code>-0.4</code> vertical velocity).</li>
  <li><strong>Controlled Standard Descent:</strong> Otherwise scales normal downward speed cleanly by <code>ladderspeed.descend_speed</code> (<code>100</code> = <code>1.0x</code>, range <code>10%</code>–<code>1000%</code>), while holding Sneak stops sliding as in vanilla.</li>
</ul>
<hr>
<h2>Configuration (4 Native GameRules)</h2>
<table>
  <thead>
    <tr>
      <th>GameRule Key</th>
      <th>Type</th>
      <th>Default</th>
      <th>Range</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>ladderspeed.climb_speed</code></td>
      <td>Integer</td>
      <td><code>100</code></td>
      <td><code>10</code> – <code>1000</code></td>
      <td>Percentage multiplier for upward climb speed (<code>100</code> = <code>1.0x</code>)</td>
    </tr>
    <tr>
      <td><code>ladderspeed.sprint_multiplier</code></td>
      <td>Integer</td>
      <td><code>150</code></td>
      <td><code>10</code> – <code>1000</code></td>
      <td>Additional percentage multiplier while sprinting (<code>150</code> = <code>1.5x</code>)</td>
    </tr>
    <tr>
      <td><code>ladderspeed.descend_speed</code></td>
      <td>Integer</td>
      <td><code>100</code></td>
      <td><code>10</code> – <code>1000</code></td>
      <td>Percentage multiplier for normal downward ladder speed (<code>100</code> = <code>1.0x</code>)</td>
    </tr>
    <tr>
      <td><code>ladderspeed.snap_descend</code></td>
      <td>Boolean</td>
      <td><code>true</code></td>
      <td><code>true</code> / <code>false</code></td>
      <td>Accelerates ladder descent when looking downward (<code>> 45</code> deg) without sneaking</td>
    </tr>
  </tbody>
</table>
<hr>
<h2>Compatibility &amp; Supported Anchors</h2>
<table>
  <thead>
    <tr>
      <th>Dimension</th>
      <th>Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Singleplayer &amp; Multiplayer</strong></td>
      <td>Shared server/client climbing kinematics</td>
    </tr>
    <tr>
      <td><strong>MC <code>26.1</code> (<code>26.1-snapshot-10+</code>)</strong></td>
      <td>Supported (<code>1.0.0+26.1</code>, Java <code>25</code>, Dasik Library <code>>=1.6.9</code>)</td>
    </tr>
    <tr>
      <td><strong>MC <code>26.2</code></strong></td>
      <td>Supported (<code>1.0.0+26.2</code>, Java <code>25</code>, Dasik Library <code>>=1.8.39</code>)</td>
    </tr>
    <tr>
      <td><strong>MC <code>26.3</code></strong></td>
      <td>Supported (<code>1.0.0+build.1+26.3</code>, Java <code>25</code>, Dasik Library <code>>=1.9.2</code>)</td>
    </tr>
  </tbody>
</table>
<hr>
<h2>Install Instructions</h2>
<ol>
  <li>Install Fabric Loader, <strong><a href="https://modrinth.com/mod/fabric-api">Fabric API</a></strong>, and <strong><a href="https://modrinth.com/mod/dasik-library">Dasik Library</a></strong>.</li>
  <li>Place the <strong>Ladder Speed</strong> JAR matching your Minecraft version inside <code>.minecraft/mods</code>.</li>
  <li>Configure speeds live via <strong>Edit Game Rules</strong> (<code>ladderspeed.*</code>) or <code>/gamerule</code>.</li>
</ol>
<hr>
<h2>Support &amp; Credits</h2>
<p align="center">
  <a href="https://ko-fi.com/dasikigaijin/tip"><img src="https://img.shields.io/badge/Ko--fi-Support%20Me-FF5E5B?style=for-the-badge&amp;logo=ko-fi&amp;logoColor=white" alt="Ko-fi"></a>
  <a href="https://sociabuzz.com/dasikigaijin/tribe"><img src="https://img.shields.io/badge/SocioBuzz-Local_Support-7BB32E?style=for-the-badge" alt="SocioBuzz"></a>
  <a href="https://saweria.co/DasikIgaijinn"><img src="https://img.shields.io/badge/Saweria-Local_Support-FFA500?style=for-the-badge" alt="Saweria"></a>
</p>
<blockquote><p><strong>Indonesian Users:</strong> SocioBuzz and Saweria support local payment methods (Gopay, OVO, Dana, etc.) if you want to support me without using PayPal or Ko-fi.</p></blockquote>
<table>
  <thead>
    <tr>
      <th>Role</th>
      <th>Author / Link</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Creator / Author</strong></td>
      <td><strong>Dasik</strong> (Rifaditya)</td>
    </tr>
    <tr>
      <td><strong>Community</strong></td>
      <td><a href="https://discord.gg/EV99bgAFqb">Official Discord</a></td>
    </tr>
    <tr>
      <td><strong>Collection</strong></td>
      <td>Instant Gratification Collection</td>
    </tr>
    <tr>
      <td><strong>License</strong></td>
      <td><a href="https://rifaditya.github.io/DSRL/license.html">Dasik Source-on-Request License (DSRL v1.0)</a></td>
    </tr>
    <tr>
      <td><strong>Source &amp; Issues</strong></td>
      <td><a href="https://github.com/Rifaditya/Instant-Gratification-ladder-speed">GitHub Repository</a></td>
    </tr>
    <tr>
      <td><strong>Documentation</strong></td>
      <td><a href="https://dasik-mc-studio.pages.dev/instant-gratification-ladder-speed/">Official Studio Docs</a></td>
    </tr>
  </tbody>
</table>
<blockquote><p><strong>Modpack Permissions &amp; Distribution:</strong><br> You are welcome to include this mod in any modpack on active official platforms. However, the mod file must be downloaded directly through official distribution channels (<strong>Modrinth</strong> or <strong>CurseForge</strong>). Re-uploading, mirroring, or redistributing the original mod JAR to third-party mirror sites, scraper portals, or unauthorized launchers is prohibited. <br><br> <strong>License &amp; Fork Guidelines (DSRL v1.0):</strong><br> This project is licensed under <a href="https://rifaditya.github.io/DSRL/license.html"><strong>DSRL v1.0</strong></a>. Substantial forks or community ports must credit Dasik (Rifaditya), remain under <strong>DSRL v1.0</strong>, and use a distinct name, ID, and icon.<br> <strong>Zero-change 1:1 re-uploads or clone forks without meaningful functional changes are not permitted.</strong></p></blockquote>
<hr>
<p align="center">
  <strong>Made for the Minecraft community</strong><br>
  <em>Part of the Instant Gratification Collection</em><br>
  <em>Description last updated: December 16, 2026</em>
</p>