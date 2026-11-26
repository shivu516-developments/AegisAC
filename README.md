# AegisAC

A configurable, evidence-first anti-cheat plugin for Paper 1.21.11 and newer Paper releases that preserve the 1.21.11 API. It uses server-side events, scores repeated signals, alerts staff, and writes evidence to the plugin data folder.

No Paper plugin can guarantee zero cheaters or reliably inspect every installed client mod. The client can omit or spoof its brand, and behavior checks can flag unusual but legitimate play. AegisAC therefore defaults to staff alerts and evidence logging. Automatic kicking is available in the config but disabled by default.

## Checks

- **Movement:** samples horizontal speed with a generous tolerance, accounts for Speed potion effects, and skips common movement modes such as flight, vehicles, swimming, riptiding, and strong knockback.
- **Reach:** measures eye-to-hitbox distance on player melee damage.
- **Click rate:** looks for sustained arm swings above the configured rate.
- **Mining pattern:** tracks recent block breaks, ore share, and whether ores were fully covered on all six neighboring faces.
- **Client brand:** the brand command and inspect report Paper's client-reported brand where available. This is a self-reported label, not an installed-mod inventory.
- **Evidence:** JSON Lines log, alert cooldown, score decay, world exclusions, bypass permission, and optional kick threshold.

Checks are heuristic. Use the score and evidence as a reason to review play, not as a standalone verdict. Custom movement, combat, mining, and world-generation rules may need higher thresholds or exclusions.

## Build

Requirements: Java 21 and Maven 3.9 or newer.

~~~sh
mvn package
~~~

The plugin JAR is written to target/AegisAC-1.0.0.jar. Copy it to the Paper server's plugins folder and restart the server. The Paper API is a provided dependency and is not bundled into the JAR.

## Commands

| Command | Permission | Purpose |
| --- | --- | --- |
| /sentinel about | none | Show scope and limits |
| /sentinel reload | aegis.admin | Reload config.yml |
| /sentinel alerts | aegis.alerts | Toggle your own alert delivery |
| /sentinel inspect <player> | aegis.inspect | Show current scores and reported client brand |
| /sentinel brand <player> | aegis.inspect | Show the reported client brand |

The commands also have the /aegis alias. Operators receive the staff permissions by default. aegis.bypass exempts a player from checks.

## Configuration

Every plugin threshold and behavior toggle is in src/main/resources/config.yml; the server copy is created in plugins/AegisAC/config.yml on first start. Edit that file and run /sentinel reload.

To enable automatic kicks, set punishments.mode to "kick" and tune punishments.kick-score. Start by collecting staff alerts and adjusting movement/reach thresholds to fit your server.

Paper Anti-Xray is configured separately in Paper's per-world config. Follow docs/paper-antixray.md.

## Compatibility

This project compiles against Paper API 1.21.11-R0.1-SNAPSHOT with Java 21. Build and run it on a matching Paper server before using it in production. It does not claim compatibility with Spigot, Folia, or future API-breaking Paper versions.
