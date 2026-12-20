<div align="center">

<img src="https://raw.githubusercontent.com/solidping/solidping/main/res/logo_256.png" alt="SolidPing" width="100">

# SolidPing

**Distributed, self-hostable uptime monitoring.**
49 check types, multi-region workers, private agents, status pages,
incidents and on-call escalation, in a single Go binary.

[Website](https://www.solidping.io) · [Docs](https://docs.solidping.io) · [Status](https://status.solidping.io) · [Discord](https://discord.gg/sdEQSynua8)

</div>

## Quick start

```bash
docker run --pull always -p 4000:4000 --name solidping --hostname solidping -v solidping-data:/data \
  -e SP_ADMIN_PASSWORD='solidpass' ghcr.io/fclairamb/solidping
```

Open http://localhost:4000 and sign in as `admin@solidping.io`.

## Repositories

| Repository | What it is |
|---|---|
| [solidping](https://github.com/solidping/solidping) | The server, web app and workers |
| [packages](https://github.com/solidping/packages) | Signed APT, RPM and APK repositories ([pkg.solidping.io](https://pkg.solidping.io)) |
| [python](https://github.com/solidping/python) | Python SDK |
| [typescript](https://github.com/solidping/typescript) | TypeScript SDK (Node, Deno, Bun) |
| [php](https://github.com/solidping/php) | PHP SDK |
| [browser-extension](https://github.com/solidping/browser-extension) | Chrome extension: incident badge, check search, notifications |
| [android-agent](https://github.com/solidping/android-agent) | Private-location agent for Android |
| [cloudron](https://github.com/solidping/cloudron) | Cloudron app package |
| [install-pings](https://github.com/solidping/install-pings) | Anonymous install statistics for self-hosted software |

Questions and ideas go to [Discussions](https://github.com/solidping/solidping/discussions) or [Discord](https://discord.gg/sdEQSynua8).
