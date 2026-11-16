<p align="center">
  <img src="assets/banner.svg" alt="Commander: self-hosted control plane for game servers" width="100%">
</p>

<p align="center">
  <b>One pane of glass for every node, every server and every player.</b><br>
  An open-source, self-hosted panel for running game servers across many machines.<br>
  Minecraft-first, on a generic engine. Plugin-first. Fully white-label.
</p>

<p align="center">
  <img alt="Licence: MIT or Apache-2.0" src="https://img.shields.io/badge/licence-MIT%20%2F%20Apache--2.0-3ecf8e">
  <img alt="Nodes: linux amd64 and arm64" src="https://img.shields.io/badge/nodes-linux%20amd64%20%7C%20arm64-4cb4ff">
  <img alt="Controller: TypeScript" src="https://img.shields.io/badge/controller-TypeScript-3178c6?logo=typescript&logoColor=white">
  <img alt="Agent: Go" src="https://img.shields.io/badge/agent-Go-00add8?logo=go&logoColor=white">
</p>

---

### ✨ Why Commander

| | | |
|---|---|---|
| 🛰️ **Nodes dial out**<br>Agents connect *to* the panel over mutual TLS. NAT and CGNAT just work, with no inbound ports. | 🔐 **Permissions down to the file**<br>Roles per org, node or server, and path rules the agent enforces on every file, SFTP and console action. | 🧩 **Plugin-first**<br>Official integrations use the same public SDK as everyone else, with only the capabilities an admin approves. |
| 🎮 **Deep Minecraft support**<br>Every major loader, Velocity networks, and Modrinth, CurseForge and Hangar built in. | 🌐 **Edge proxy**<br>Many servers on port 25565, routed by hostname. Empty servers sleep and wake when someone joins. | 🎨 **White-label**<br>Your name, logo, colours and sign-in page, per org and per domain. |

### 📦 Repositories

| | Repository | What it is |
|---|---|---|
| 🖥️ | **[Commander](https://github.com/Commander-Panel/Commander-Private)** | The panel: controller, web UI, plugin SDK and deployment. **Start here.** |
| 🛰️ | **[Agent](https://github.com/Commander-Panel/Agent)** | The Go agent that runs on each node |
| 🧩 | **[Official-Plugins](https://github.com/Commander-Panel/Official-Plugins)** | Content sources, sign-in providers, backups, DNS, notifications and themes |
| 📜 | **[Official-Blueprints](https://github.com/Commander-Panel/Official-Blueprints)** | Server types for Minecraft, Hytale, databases and more, synced to every panel |

### 🚀 Get started

- **Run a panel:** the [quick start](https://github.com/Commander-Panel/Commander-Private#quick-start) takes one Docker Compose file and a DNS name.
- **Write a plugin:** the [Plugin SDK guide](https://github.com/Commander-Panel/Commander-Private/blob/master/docs/plugin-sdk.md).
- **Add a game:** the [blueprint guide](https://github.com/Commander-Panel/Official-Blueprints#anatomy-of-a-blueprint).

### 🤝 Community

| | |
|---|---|
| 💬 **Questions and ideas** | [Discussions](https://github.com/Commander-Panel/Commander-Private/discussions) |
| 🐛 **Bugs** | [Open an issue](https://github.com/Commander-Panel/Commander-Private/issues/new/choose) |
| 🛠️ **Contributing** | [CONTRIBUTING.md](https://github.com/Commander-Panel/Commander-Private/blob/master/CONTRIBUTING.md). Look for [`good first issue`](https://github.com/Commander-Panel/Commander-Private/labels/good%20first%20issue) |
| 🔒 **Security** | [Report a vulnerability privately](https://github.com/Commander-Panel/Commander-Private/security/advisories/new) |

<p align="center">
  <sub>Commander is free and open source under MIT or Apache-2.0. Everyone taking part follows the <a href="https://github.com/Commander-Panel/Commander-Private/blob/master/CODE_OF_CONDUCT.md">Code of Conduct</a>.</sub>
</p>
