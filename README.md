# **Vulcan Anti-Cheat Configuration & False Flag Fixes** ⚡
### **Minecraft 1.8 – 1.21+**

A complete collection of **documentation, optimization tips, and setup guides** for Vulcan Anti-Cheat on:

- **Spigot**
- **Paper**
- **Purpur**
- **Folia**

Need a fully optimized setup, regular check updates, or custom presets?

## 👉 **[Explore VulcanConfig](https://vulcanconfig.com)**

---

## 🎯 **Why Optimize Your Vulcan Config?**

Vulcan Anti-Cheat is powerful right out of the box—but competitive servers often need careful tuning.

Without optimization, high ping, lag spikes, unusual movement, or custom combat mechanics can lead to **frustrating false positives**.

### **What This Repository Covers**

- 🚫 **Fewer False Flags**
  Fine-tuned sensitivity for **Speed, Fly, Timer, and Scaffold** checks.

- 🎮 **Gamemode Presets**
  Balanced configurations for:

  - **BoxPvP**
  - **Practice / Duels**
  - **Survival — SMP**
  - **Factions**

- ⚙️ **Packet & Performance Optimization**
  Improved check intervals and punishment thresholds to maintain stable **TPS** under heavy player loads.

- 🧩 **Modern Version Support**
  Tested across **Minecraft 1.8.8 through 1.21+**, including:

  - **ViaVersion**
  - **GeyserMC / Bedrock Edition**
  - **Floodgate compatibility**

---

## 🚀 **Quick Setup Guide**

> ⚠️ **Stop your server completely before editing Vulcan configuration files.**

1. **Stop the Minecraft server**
2. **Back up your existing Vulcan files:**
   - `/plugins/Vulcan/config.yml`
   - `/plugins/Vulcan/checks.yml`
3. **Download the latest optimized configuration** from [VulcanConfig](https://vulcanconfig.com)
4. **Replace the default Vulcan files** inside `/plugins/Vulcan/`
5. **Restart the server**
6. **Check for errors** with:

```text
/vulcan verbose
```

---

# 🔧 **Common Issues & Troubleshooting**

## 📶 High-Ping Player False Positives

Players with **150ms+ ping** may trigger **Timer, Velocity, or movement-based checks**.

### **Recommended Fixes**

- Slightly increase buffer thresholds for movement checks.
- Enable **ping-based leniency**.
- Avoid making global sensitivity changes when only a few players are affected.

---

## 🪨 Bedrock & GeyserMC Compatibility

Bedrock Edition uses **different movement and combat packet behavior** than Java Edition.

To prevent unfair kicks:

- Configure **Floodgate** and **Bedrock exemptions** correctly.
- Review Bedrock-specific movement settings.
- Use a **pre-configured Vulcan setup** from [VulcanConfig](https://vulcanconfig.com).

---

# 🔗 **Links & Resources**

- 🌐 **Official Website:** [VulcanConfig](https://vulcanconfig.com)
- 🖥️ **Supported Platforms:** **Spigot · Paper · Purpur · Folia**
