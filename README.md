<div align="center">

# All-in-one Jellyfin Media Server

A self-hosted media server in a single Docker Compose file: **Jellyfin**, the ***arr** stack, **qBittorrent behind a VPN kill switch (Gluetun)**, automatic cleanup of bad downloads and subtitles.

<img src="https://jellyfin.org/images/logo.svg" height="60" alt="Jellyfin">

</div>

---

## Table of contents

- [Services](#services)
- [How it works](#how-it-works)
- [Prerequisites](#prerequisites)
- [VPN](#vpn)
- [Installation](#installation)
- [Accessing the applications](#accessing-the-applications)
- [Configuration guide](#configuration-guide)
- [Going further: quality profiles](#going-further-quality-profiles)
- [Updating](#updating)
- [Troubleshooting](#troubleshooting)
- [Disclaimer](#disclaimer)

---

## Services

|                                                                                                              | Service                                                | Role                                                                         |  Port   |
| :----------------------------------------------------------------------------------------------------------: | ------------------------------------------------------ | ---------------------------------------------------------------------------- | :-----: |
|                         <img src="https://jellyfin.org/images/logo.svg" width="90">                          | [Jellyfin](https://jellyfin.org)                       | Media server: streams movies and TV shows to all your devices                | `8096`  |
| <img src="https://raw.githubusercontent.com/Fallenbagel/jellyseerr/develop/public/logo_full.svg" width="90"> | [Seerr](https://github.com/seerr-team/seerr)           | Request portal: users ask for a movie or show, it is sent to Radarr/Sonarr   | `5055`  |
| <img src="https://github.com/Morzomb/All-jellyfin-media-server/raw/Main/image/sonarr/sonarr.png" width="90"> | [Sonarr](https://sonarr.tv)                            | Finds, downloads and organizes TV shows                                      | `8989`  |
|          <img src="https://warlord0blog.files.wordpress.com/2022/01/radarr_logo-1.png" width="90">           | [Radarr](https://radarr.video)                         | Finds, downloads and organizes movies                                        | `7878`  |
|                           <img src="https://prowlarr.com/logo/128.png" width="60">                           | [Prowlarr](https://prowlarr.com)                       | Indexer manager: configure trackers once, synced to Sonarr and Radarr        | `9696`  |
|    <img src="https://raw.githubusercontent.com/ThePhaseless/Byparr/main/icon/logo-byparr.svg" width="60">    | [Byparr](https://github.com/ThePhaseless/Byparr)       | Solves Cloudflare challenges for Prowlarr (drop-in FlareSolverr replacement) | `8191`  |
|             <img src="https://a.fsdn.com/allura/p/qbittorrent/icon?1518743661?&w=90" width="60">             | [qBittorrent](https://www.qbittorrent.org)             | Torrent client, **only reachable through the VPN**                           | `8080`  |
|           <img src="https://raw.githubusercontent.com/qdm12/gluetun/master/title.svg" width="90">            | [Gluetun](https://github.com/qdm12/gluetun)            | VPN client (NordVPN or ProtonVPN) with a kill switch for qBittorrent         |    —    |
|      <img src="https://raw.githubusercontent.com/Cleanuparr/Cleanuparr/main/Logo/logo.svg" width="60">       | [Cleanuparr](https://github.com/Cleanuparr/Cleanuparr) | Removes stalled, slow and malicious downloads, then triggers a new search    | `11011` |
|                     <img src="https://www.bazarr.media/assets/img/logo.png" width="90">                      | [Bazarr](https://www.bazarr.media)                     | Downloads subtitles for your movies and shows                                | `6767`  |

---

## How it works

<p align="center">
  <img src="docs/architecture.svg" alt="Architecture: Seerr → Sonarr/Radarr → Prowlarr/Byparr → qBittorrent behind Gluetun (NordVPN or ProtonVPN) → downloads → media library → Jellyfin (at home or through Tailscale), with Cleanuparr and Bazarr" width="100%">
</p>

- **qBittorrent shares Gluetun's network** (`network_mode: service:gluetun`). If the VPN drops, qBittorrent has no Internet at all: your real IP never leaks.
- Because of that, other containers reach qBittorrent at **`gluetun:8080`** (the Gluetun service name), not `qbittorrent:8080`. The old name `nordvpn` still works as an alias for existing installs.
- Every service mounts `COMMON_PATH` at the **same path** as on the host, so download and media paths are identical everywhere and hardlinks work.

---

## Prerequisites

- A Linux host (Debian 12+ or Ubuntu 22.04/24.04 LTS), ideally **4 CPU cores and 8 GB RAM**.
- Docker and the Docker Compose plugin:

  ```bash
  curl -fsSL https://get.docker.com -o get-docker.sh
  sh get-docker.sh
  sudo usermod -aG docker $USER   # then log out and back in
  ```

- A **NordVPN** or **ProtonVPN** subscription (see [VPN](#vpn)).

---

## VPN

qBittorrent only goes online through [Gluetun](https://github.com/qdm12/gluetun). This guide covers **NordVPN** and **ProtonVPN**; Gluetun supports [many other providers](https://github.com/qdm12/gluetun-wiki/tree/main/setup/providers) if you adapt the `VPN_*` variables.

|                 | NordVPN                       | ProtonVPN                          |
| --------------- | ----------------------------- | ---------------------------------- |
| Protocol        | OpenVPN                       | WireGuard                          |
| Credentials     | Service username and password | WireGuard private key              |
| Port forwarding | No                            | Yes (more peers, faster downloads) |

### NordVPN

On [my.nordaccount.com](https://my.nordaccount.com):

1. Open **NordVPN** in the menu.

   <img src="docs/images/vpn/nordvpn-1.png" alt="NordVPN in the account menu">

2. Under *Manual setup*, click **Set up NordVPN manually**.

   <img src="docs/images/vpn/nordvpn-2.png" width="700" alt="Set up NordVPN manually">

3. Copy the **service credentials**. These are *not* your account email and password.

   <img src="docs/images/vpn/nordvpn-3.png" width="700" alt="NordVPN service credentials">

Then in your `.env`:

```bash
VPN_SERVICE_PROVIDER=nordvpn
VPN_TYPE=openvpn
OPENVPN_USER=your_service_username
OPENVPN_PASSWORD=your_service_password
SERVER_COUNTRIES=Belgium,Spain,Germany
```

### ProtonVPN

A paid plan is required: the free plan does not allow P2P. On [account.protonvpn.com](https://account.protonvpn.com/downloads):

1. Open **Downloads**.

   <img src="docs/images/vpn/protonvpn-1.png" alt="Downloads in the ProtonVPN account menu">

2. Under *WireGuard configuration*, give the configuration a name, select **GNU/Linux**, enable **NAT-PMP (Port Forwarding)**, then click **Create** next to any server. Gluetun picks the server itself from `SERVER_COUNTRIES`: the key works on all of them.

   <img src="docs/images/vpn/protonvpn-2.png" width="700" alt="ProtonVPN WireGuard configuration with NAT-PMP enabled">

3. Copy the value of **`PrivateKey`**.

   <img src="docs/images/vpn/protonvpn-3.png" width="450" alt="Generated WireGuard configuration">

   > [!CAUTION]
   > The private key is only shown once. Copy it, or download the file, before clicking **Close**.

Then in your `.env`:

```bash
VPN_SERVICE_PROVIDER=protonvpn
VPN_TYPE=wireguard
WIREGUARD_PRIVATE_KEY=your_private_key
VPN_PORT_FORWARDING=on
SERVER_COUNTRIES=Belgium,Spain,Germany
```

Gluetun then only uses servers that support port forwarding and sends the forwarded port to qBittorrent automatically. For that, enable **Options → WebUI → Bypass authentication for clients on localhost** in qBittorrent.

### Checking the VPN

Once the stack is running:

```bash
docker exec qbittorrent curl -s https://ipinfo.io
```

The IP and country must be the VPN server's, never your own. You can also paste the IP into an IP lookup site:

<img src="docs/images/vpn/ip-check.png" width="600" alt="IP lookup showing a VPN server">

Gluetun logs, including the forwarded port with ProtonVPN:

```bash
docker logs GlueTun-VPN --since 1h
```

---

## Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/AlekNomu/jellyfin-media-server.git
   cd jellyfin-media-server
   ```

2. **Get your VPN credentials**: see [NordVPN](#nordvpn) or [ProtonVPN](#protonvpn).

3. **Create your `.env`**

   ```bash
   cp .env.example .env
   nano .env
   ```

   | Variable                            | Description                                                               |
   | ----------------------------------- | ------------------------------------------------------------------------- |
   | `COMMON_PATH`                       | Root folder for configs, downloads and media (e.g. `/mnt/media`)          |
   | `TZ`                                | Your timezone (e.g. `Europe/Paris`)                                       |
   | `SERVER_COUNTRIES`                  | One or more VPN countries, comma separated (e.g. `Belgium,Spain,Germany`) |
   | `VPN_SERVICE_PROVIDER` / `VPN_TYPE` | `nordvpn` + `openvpn`, or `protonvpn` + `wireguard`                       |
   | `OPENVPN_USER` / `OPENVPN_PASSWORD` | NordVPN only: service credentials                                         |
   | `WIREGUARD_PRIVATE_KEY`             | ProtonVPN only: WireGuard private key                                     |
   | `VPN_PORT_FORWARDING`               | ProtonVPN only: `on`                                                      |

   > [!CAUTION]
   > `.env` contains your VPN credentials. It is ignored by git: never commit it.

4. **Start the stack**

   ```bash
   docker compose up -d
   ```

   To stop it:

   ```bash
   docker compose down
   ```

---

## Accessing the applications

Replace `localhost` with your server's IP address on your local network (e.g. `http://192.168.1.50:8096`). Run `hostname -I` on the server to find it.

| Application | URL                    |
| ----------- | ---------------------- |
| Jellyfin    | http://localhost:8096  |
| Seerr       | http://localhost:5055  |
| Sonarr      | http://localhost:8989  |
| Radarr      | http://localhost:7878  |
| Prowlarr    | http://localhost:9696  |
| qBittorrent | http://localhost:8080  |
| Bazarr      | http://localhost:6767  |
| Cleanuparr  | http://localhost:11011 |

### From outside your home (Tailscale)

[Tailscale](https://tailscale.com) gives your devices a private network with the server, without opening any port on your router. It is installed **on the host**, not in Docker, so it does not interfere with Gluetun.

1. On the server:

   ```bash
   curl -fsSL https://tailscale.com/install.sh | sh
   sudo tailscale up
   ```

   Open the link it prints and sign in.

2. Install the Tailscale app on your phone, laptop or TV and sign in with the same account.
3. Check that **MagicDNS** is enabled in the [admin console](https://login.tailscale.com/admin/dns) (it is by default). Your server is then reachable by its name from anywhere, e.g. `http://media-server:8096` for Jellyfin. Run `tailscale status` on the server to see its name.
4. *(Recommended)* In the [admin console](https://login.tailscale.com/admin/machines), open the server's **⋯** menu and choose **Disable key expiry**, otherwise it drops off the network after 180 days.

In the Jellyfin apps, use `http://media-server:8096` as the server address: it works both at home and away, as long as Tailscale is connected.

---

## Configuration guide

> [!IMPORTANT]
> Replace `COMMON_PATH` below with the value from your `.env`. Containers talk to each other using their **service name** (`sonarr`, `radarr`, `prowlarr`, `byparr`…), except qBittorrent which is reached at **`gluetun`**.

### qBittorrent

1. Get the temporary admin password: `docker logs qbittorrent`, then log in with `admin` and change it in **Options → WebUI**.
2. **Options → Downloads**:
   - Default Torrent Management Mode: **Automatic**
   - Default Save Path: `COMMON_PATH/qbittorrent/downloads`

   <img src="docs/images/qbittorrent/downloads.png" width="429" alt="qBittorrent saving management">

3. Create two categories (right-click **Categories → All → Add category**):

   | Category | Save path                                  |
   | -------- | ------------------------------------------ |
   | `radarr` | `COMMON_PATH/qbittorrent/downloads/radarr` |
   | `sonarr` | `COMMON_PATH/qbittorrent/downloads/sonarr` |

   <img src="docs/images/qbittorrent/category.png" width="304" alt="radarr category">

4. *(ProtonVPN only)* **Options → WebUI**: enable **Bypass authentication for clients on localhost**. Gluetun uses it to send the forwarded port to qBittorrent; without it, port forwarding has no effect.

### Radarr

1. **Settings → Media Management → Add Root Folder**: `COMMON_PATH/radarr/movies`. Keep **Use Hardlinks instead of Copy** enabled (default, under *Show Advanced → Importing*).

   <img src="docs/images/radarr/rootfolder.png" width="666" alt="Radarr root folder">

2. **Settings → Download Clients → + → qBittorrent**:
   - Host: `gluetun` · Port: `8080`
   - Username / Password: your qBittorrent credentials
   - Category: `radarr`

   <img src="docs/images/radarr/download-client.png" width="443" alt="qBittorrent download client in Radarr">

3. Click **Test**, then **Save**.

### Sonarr

Same as Radarr, with:
- Root folder: `COMMON_PATH/sonarr/tv`
- Download client category: `sonarr`

<img src="docs/images/sonarr/rootfolder.png" width="666" alt="Sonarr root folder">

<img src="docs/images/sonarr/download-client.png" width="445" alt="qBittorrent download client in Sonarr">

### Prowlarr

1. **Settings → Indexers → + → FlareSolverr** (Byparr uses the same API):
   - Name: `Byparr`
   - Tags: `byparr`
   - Host: `http://byparr:8191/`
   - Request timeout: `120` (click *Show Advanced* to see it)

   <img src="docs/images/prowlarr/byparr.png" width="440" alt="Byparr indexer proxy in Prowlarr">

2. **Indexers → Add Indexer**: add your trackers and give them the `byparr` tag. Prowlarr only sends a request through Byparr when it detects a Cloudflare challenge, so tagging every indexer is harmless.
3. **Settings → Apps**:
   - Radarr: Prowlarr server `http://prowlarr:9696`, Radarr server `http://radarr:7878`, API key from Radarr (*Settings → General*)
   - Sonarr: Prowlarr server `http://prowlarr:9696`, Sonarr server `http://sonarr:8989`, API key from Sonarr

   <img src="docs/images/prowlarr/app.png" width="440" alt="Radarr app in Prowlarr">

   Indexers are then synced to Sonarr and Radarr automatically.

> [!TIP]
> If an indexer never shows up in Sonarr/Radarr, Prowlarr's test failed: the indexer returned no results in the app's categories. Check *System → Logs* in Prowlarr.

### Cleanuparr

1. Open http://localhost:11011 and create your admin account.
2. **Download Clients → Add Client**: qBittorrent, host `http://gluetun:8080`, with your qBittorrent credentials.

   <img src="docs/images/cleanuparr/download-client.png" width="342" alt="qBittorrent client in Cleanuparr">

3. **Media Managers**: add Radarr (`http://radarr:7878`) and Sonarr (`http://sonarr:8989`) with their API keys.

   <img src="docs/images/cleanuparr/media-managers.png" width="618" alt="Radarr and Sonarr in Cleanuparr">

4. Enable the modules you want:
   - **Queue Cleaner**: removes stalled, slow, metadata-stuck and failed-import downloads after a number of strikes.
   - **Malware Blocker**: skips unwanted files (`.exe`, `.lnk`, `.iso`…). Under **Arr Blocklists**, set the blocklist path of Sonarr and Radarr to the community list [`https://raw.githubusercontent.com/Cleanuparr/Cleanuparr/main/blacklist`](https://raw.githubusercontent.com/Cleanuparr/Cleanuparr/main/blacklist).

   <img src="docs/images/cleanuparr/blocklist.png" width="288" alt="Community blocklist in the Malware Blocker">

5. *(Recommended)* **General → Internet Connectivity Check**: the queue cleaner skips its run during an Internet outage instead of striking healthy downloads.

### Jellyfin

1. Open http://localhost:8096 and follow the setup wizard.
2. Add the libraries:
   - Movies: `COMMON_PATH/radarr/movies`
   - Shows: `COMMON_PATH/sonarr/tv`

   <img src="docs/images/jellyfin/library.png" width="501" alt="Movies library folder in Jellyfin">

### Seerr

1. Open http://localhost:5055 and sign in with your Jellyfin account (Jellyfin URL: `http://jellyfin:8096`).
2. **Settings → Services**: add Radarr (`radarr`, port `7878`) and Sonarr (`sonarr`, port `8989`) with their API keys, root folders and quality profiles.

   <img src="docs/images/seerr/services.png" width="477" alt="Radarr and Sonarr in Seerr">

### Bazarr

1. Open http://localhost:6767.
2. **Settings → Sonarr**: host `sonarr`, port `8989`, API key. **Settings → Radarr**: host `radarr`, port `7878`, API key.

   <img src="docs/images/bazarr/sonarr.png" width="798" alt="Sonarr connection in Bazarr">

3. **Settings → Providers**: add your subtitle providers (OpenSubtitles.com, Gestdown for Addic7ed…).

   <img src="docs/images/bazarr/providers.png" width="798" alt="Subtitle providers in Bazarr">

4. **Settings → Languages**: pick your languages in **Languages Filter**, create a language profile, then set it as the default profile for series and movies.

   <img src="docs/images/bazarr/languages-filter.png" width="798" alt="Languages filter">

   <img src="docs/images/bazarr/profile.png" width="798" alt="Language profile">

   <img src="docs/images/bazarr/default-profiles.png" width="798" alt="Default language profiles">

---

## Going further: quality profiles

Out of the box, Sonarr and Radarr grab whatever matches their default quality profiles. To pick releases more carefully (preferred groups, HDR/Dolby Vision, x265, French audio, no low-quality encodes…), the community maintains [TRaSH Guides](https://trash-guides.info). Two tools apply them for you instead of setting dozens of custom formats by hand:

| Tool                                                  | What it does                                                                                                                                             |
| ----------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Recyclarr](https://github.com/recyclarr/recyclarr)   | Syncs TRaSH Guides quality profiles, custom formats and quality sizes to Sonarr and Radarr, from one YAML file. The most widely used option.             |
| [Configarr](https://github.com/raydak-labs/configarr) | Same idea, compatible with Recyclarr templates, and also lets you add your own custom formats (handy for language-specific releases, e.g. French MULTi). |

Both run as a one-shot container, by hand or on a schedule, and need only the Sonarr/Radarr URL and API key. They are optional: this stack works fine without them, so add one only if the default profiles don't suit you. Follow their documentation, as profiles and options change over time.

---

## Updating

```bash
docker compose pull
docker compose up -d
```

> [!WARNING]
> Always restart with `docker compose up -d` from this folder. Starting only a few services leaves the others stopped.

> [!NOTE]
> The VPN service used to be called `nordvpn`. If you installed an older version, run `docker compose up -d --remove-orphans` once after updating, so the old container is replaced by `gluetun`. Apps that still point to `nordvpn:8080` keep working.

---

## Troubleshooting

| Problem                                   | Fix                                                                                                                                |
| ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| qBittorrent never starts                  | It waits for Gluetun to be healthy. Check `docker logs GlueTun-VPN`: usually wrong VPN credentials or an empty `SERVER_COUNTRIES`. |
| Radarr/Sonarr test to qBittorrent fails   | The host must be `gluetun`, not `qbittorrent` or `localhost`.                                                                      |
| Downloads never start                     | Check the VPN with `docker exec qbittorrent curl -s https://ipinfo.io`. No answer means the tunnel is down.                        |
| Imports copy files instead of hardlinking | Downloads and media must be on the same disk, under `COMMON_PATH`.                                                                 |
| An indexer is missing in Sonarr/Radarr    | Its test failed in Prowlarr: see *System → Logs*. For Cloudflare errors, check that it has the `byparr` tag.                       |
| Jellyfin unreachable away from home       | Tailscale must be connected on your device, and the server must show up in `tailscale status`.                                     |
| A container misbehaves                    | `docker logs <container>`, then `docker compose up -d` from the repo folder.                                                       |

---

## Disclaimer

This project is for educational purposes and for managing media you have the right to access. You are responsible for complying with the laws of your country and the terms of the services you use.
