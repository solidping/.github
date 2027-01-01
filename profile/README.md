<div align="center">

<img src="https://raw.githubusercontent.com/solidping/solidping/main/res/logo_256.png" alt="SolidPing" width="100">

# SolidPing

**Distributed, self-hostable uptime monitoring.**
51 check types, multi-region workers, private agents, status pages,
incidents and on-call escalation, in a single Go binary.

[Website](https://www.solidping.io) · [Docs](https://docs.solidping.io) · [Status](https://status.solidping.io) · [Discord](https://discord.gg/sdEQSynua8)

</div>

## Quick start

```bash
docker run --pull always -p 4000:4000 --name solidping --hostname solidping -v solidping-data:/data \
  -e SP_ADMIN_PASSWORD='solidpass' ghcr.io/solidping/solidping
```

Open http://localhost:4000 and sign in as `admin@solidping.io`.

## Repositories

### Server and agents

| Repository | What it is |
|---|---|
| [solidping](https://github.com/solidping/solidping) | The server, web app and workers |
| [android-agent](https://github.com/solidping/android-agent) | Private-location agent for Android devices |
| [esp32-agent](https://github.com/solidping/esp32-agent) | Private-location agent for ESP32 boards (prototype) |

### Apps and integrations

| Repository | What it is |
|---|---|
| [android](https://github.com/solidping/android) | Android app: dashboard, critical alerts, widgets |
| [apple](https://github.com/solidping/apple) | iPhone, iPad and Apple Watch app: dashboard, push alerts, widgets |
| [browser-extension](https://github.com/solidping/browser-extension) | Chrome and Firefox extension: incident badge, check search, notifications |
| [solidping-raycast](https://github.com/solidping/solidping-raycast) | Raycast extension: check search, incidents, uptime in the menu bar |
| [solidping-plugin](https://github.com/solidping/solidping-plugin) | Plugin for Codex and Claude Code, through the SolidPing MCP server |
| [home-assistant](https://github.com/solidping/home-assistant) | Home Assistant integration: checks as entities, live incidents |
| [pelican](https://github.com/solidping/pelican) | Plugin for the Pelican game server panel |
| [esp32-display](https://github.com/solidping/esp32-display) | Status display for ESP32-S3 touch screens |

### SDKs and infrastructure as code

| Repository | What it is |
|---|---|
| [python](https://github.com/solidping/python) | Python SDK |
| [typescript](https://github.com/solidping/typescript) | TypeScript SDK (Node, Deno, Bun) |
| [php](https://github.com/solidping/php) | PHP SDK |
| [terraform-provider-solidping](https://github.com/solidping/terraform-provider-solidping) | Terraform / OpenTofu provider |
| [ansible-collection-solidping](https://github.com/solidping/ansible-collection-solidping) | Ansible collection |

### Packages and app stores

| Repository | What it is |
|---|---|
| [packages](https://github.com/solidping/packages) | Signed APT, RPM, APK and pacman repositories ([pkg.solidping.io](https://pkg.solidping.io)) |
| [homebrew-tap](https://github.com/solidping/homebrew-tap) | Homebrew tap |
| [nur-packages](https://github.com/solidping/nur-packages) | Nix packages (NUR) |
| [scoop-bucket](https://github.com/solidping/scoop-bucket) | Scoop bucket for Windows |
| [chocolatey-packages](https://github.com/solidping/chocolatey-packages) | Chocolatey packages for Windows |
| [proto-plugins](https://github.com/solidping/proto-plugins) | proto plugins for the `sp` CLI |
| [cloudron](https://github.com/solidping/cloudron) | Cloudron app package |
| [hassio-addons](https://github.com/solidping/hassio-addons) | Home Assistant add-on that runs the server |
| [solidping_ynh](https://github.com/solidping/solidping_ynh) | YunoHost package |
| [umbrel-app-store](https://github.com/solidping/umbrel-app-store) | Umbrel community app store |
| [unraid-templates](https://github.com/solidping/unraid-templates) | Unraid Community Applications templates |

### Other

| Repository | What it is |
|---|---|
| [install-pings](https://github.com/solidping/install-pings) | Anonymous install statistics for self-hosted software |

Questions and ideas go to [Discussions](https://github.com/solidping/solidping/discussions) or [Discord](https://discord.gg/sdEQSynua8).
