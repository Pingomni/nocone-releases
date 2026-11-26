# NOCOne

Self-hosted network monitoring from [PingOmni](https://pingomni.com): it discovers devices, polls them over SNMP, graphs traffic and raises alerts.

This repository holds the releases and the installer. Each release is a `.deb` package with a signature beside it.

## Install

On Ubuntu 22.04 or newer, or Debian 12 or newer, on x86-64, as root:

```bash
curl -fsSL https://raw.githubusercontent.com/Pingomni/nocone-releases/main/install.sh | sudo bash
```

To serve it at your own name with a Let's Encrypt certificate (the name must already point at the server, with ports 80 and 443 reachable):

```bash
curl -fsSLO https://raw.githubusercontent.com/Pingomni/nocone-releases/main/install.sh
sudo bash install.sh --domain noc.example.com --email you@example.com
```

The installer downloads the latest release, checks its signature against NOCOne's release key, and sets up everything on the one server: PostgreSQL, the metric store (VictoriaMetrics), HTTPS and the first administrator. At the end it prints the address and a first password, which you change at the first sign-in.

To see what it would do without changing anything:

```bash
sudo bash install.sh --dry-run
```

Running it again is safe: it brings the package up to date and leaves settings, data and passwords alone. `sudo bash install.sh --help` lists every option.

## Update

In the app, open Settings → Updates. It shows the latest release here and installs it after checking its signature and backing up the database.

## Contact

support@pingomni.com
