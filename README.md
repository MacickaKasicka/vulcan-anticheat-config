Vulcan Anti-Cheat Configuration & False Flag Fixes (1.8 – 1.21+)

This repository provides documentation, optimization tips, and setup guides for Vulcan Anti-Cheat on Spigot, Paper, Purpur, and Folia Minecraft servers.
For the full optimized configuration, regular check updates, and custom presets, visit VulcanConfig.

Why Optimize Your Vulcan Config?

Out of the box, Vulcan Anti-Cheat offers strong detection, but competitive gamemodes often require fine-tuning to prevent false positives caused by high ping, lag spikes, or specific combat mechanics.

Key Improvements Covered

• Reduced False Flags: Adjusted sensitivity thresholds for Speed, Fly, Timer, and Scaffold checks during normal gameplay and high latency.
• Gamemode Presets: Balanced values tailored for BoxPvP, Practice / Duels, Survival (SMP), and Factions.
• Packet & Performance Optimization: Tweaked check intervals and punishment thresholds to keep server TPS stable under heavy player loads.
• Modern Version Support: Tested across Minecraft versions 1.8.8 through 1.21+, including ViaVersion and Geyser/Bedrock compatibility adjustments.

Quick Setup Guide

1. Stop your Minecraft server completely before making changes.
2. Back up your existing /plugins/Vulcan/config.yml and checks.yml files.
3. Download the latest tuned configuration files from vulcanconfig.com.
4. Replace the default files in your /plugins/Vulcan/ directory.
5. Start the server and verify there are no console errors using /vulcan verbose.

Common Issues & Troubleshooting


High-Ping Player False Positives

If players with 150ms+ ping trigger Timer or Velocity flags:
• Increase the buffer threshold slightly on movement-based checks.
• Enable ping-based leniency in your configuration settings.

Bedrock (GeyserMC) Compatibility

Bedrock players use different movement and combat packets than Java clients. Make sure to configure floodgate/bedrock exemptions properly or use a pre-configured setup from VulcanConfig to avoid unfair kicks.

Links & Resources

• Official Website & Full Configs: https://vulcanconfig.com
• Supported Platforms: Spigot, Paper, Purpur, Folia
