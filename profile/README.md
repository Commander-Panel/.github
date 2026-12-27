<p align="center">
  <img src="assets/banner.svg" alt="Commander. Every server, one panel." width="100%">
</p>

<p align="center">
  Commander lets you run game servers for your friends, your community or your customers on machines you control, from one website.<br>
  It's built for Minecraft first and works for other games too. It's free and open source.
</p>

<p align="center">
  <img alt="Licence: MIT or Apache-2.0" src="https://img.shields.io/badge/licence-MIT%20%2F%20Apache--2.0-0a1730">
  <img alt="Machines: linux amd64 and arm64" src="https://img.shields.io/badge/machines-linux%20amd64%20%7C%20arm64-7a3fea">
  <img alt="Controller: TypeScript" src="https://img.shields.io/badge/controller-TypeScript-3178c6?logo=typescript&logoColor=white">
  <img alt="Companion: Go" src="https://img.shields.io/badge/companion-Go-00add8?logo=go&logoColor=white">
</p>

---

### Why Commander

**Use any machine, even one at home.** Install Companion, a small program, on a spare PC, a Raspberry Pi or a rented server, and it shows up in your panel. It connects out to the panel itself, so you don't need to forward ports on your router or set up certificates for each machine. Other panels usually need both.

**Give helpers exactly the access they need.** Let a builder edit the world folder without touching the config, or let a moderator use the console without reading your files. Other panels give access to a whole server at a time, and finer control usually means a paid add-on.

**Minecraft without the busywork.**

- Pick Paper, Fabric, Forge or any other major loader, and the right Java version comes with it.
- Install mods, plugins and modpacks from Modrinth, CurseForge and Hangar inside the panel, and undo a modpack update if it breaks something. When CurseForge doesn't allow a file to be downloaded automatically, Commander lists it and checks the copy you upload.
- Let Bedrock players join your Java server in one click.
- Link servers into a Velocity network without editing config files.

**Many servers, one address.** Give each server its own name, like `survival.example.com`, and players connect on the usual port. Commander can create the DNS records for you. Empty servers go to sleep to save memory and start again when someone joins.

**Backups you can actually restore from.** Backups only save what changed, so you can keep many of them, and you can restore one file without rolling back the whole server. Every config change is kept too, so you can see what changed and put it back.

**Make it yours.** Use your own name, logo, colours and sign-in page, per community or per domain, so it looks like part of your site.

**Add what's missing.** Extra features come as extensions from a built-in marketplace, and each extension only gets the access an admin approves. The official extensions are built the same way, so anything they do, yours can do too.

It also updates Companion from the panel, sends alerts to your phone, and works with sign-in through Discord, Steam, Google and passkeys.

### Repositories

| Repository | What it is |
|---|---|
| [Commander](https://github.com/Commander-Panel/Commander-Private) | The panel: controller, web UI, plugin SDK and deployment. Start here. |
| [Agent](https://github.com/Commander-Panel/Agent) | Companion, the program that runs on each machine and manages its servers |
| [Official-Plugins](https://github.com/Commander-Panel/Official-Plugins) | Content sources, sign-in providers, backups, DNS, notifications and themes |
| [Official-Blueprints](https://github.com/Commander-Panel/Official-Blueprints) | Server types for Minecraft, Hytale, databases and more, synced to every panel |

### Getting started

- To run a panel, follow the [quick start](https://github.com/Commander-Panel/Commander-Private#quick-start). You need one Docker Compose file and a domain name.
- To write an extension, read the [plugin SDK guide](https://github.com/Commander-Panel/Commander-Private/blob/master/docs/plugin-sdk.md).
- To add a game, read the [blueprint guide](https://github.com/Commander-Panel/Official-Blueprints#anatomy-of-a-blueprint).

### Getting involved

- Ask questions and share ideas in [Discussions](https://github.com/Commander-Panel/Commander-Private/discussions).
- Report bugs by [opening an issue](https://github.com/Commander-Panel/Commander-Private/issues/new/choose).
- To contribute, read [CONTRIBUTING.md](https://github.com/Commander-Panel/Commander-Private/blob/master/CONTRIBUTING.md). Issues labelled [`good first issue`](https://github.com/Commander-Panel/Commander-Private/labels/good%20first%20issue) are a good place to begin.
- Report security problems [privately](https://github.com/Commander-Panel/Commander-Private/security/advisories/new), not in an issue.

<p align="center">
  <sub>Commander is free and open source under MIT or Apache-2.0. Everyone taking part follows the <a href="https://github.com/Commander-Panel/Commander-Private/blob/master/CODE_OF_CONDUCT.md">Code of Conduct</a>.</sub>
</p>
