# ServerPeak releases

Signed releases of ServerPeak: your own server panel, with HTTPS, deploys, databases, secrets,
backups and an MCP endpoint for Claude Code, on your own Ubuntu server. The source is not in this
repository; it holds only the signed release files.

## Install

On a fresh Ubuntu 24.04 or 26.04 server (amd64 or arm64), as root or with sudo:

```sh
curl -fsSL https://cloud.peakuse.com/install | sudo bash
```

It asks before it changes anything, then prints the address to open and a setup code. In the
browser you choose the panel's domain and create your admin passkey.

For scripts, with no questions:

```sh
curl -fsSL https://cloud.peakuse.com/install | sudo bash -s -- --yes
```

The short link redirects to the latest `install.sh` here, which works the same way:
`https://github.com/heyhicham/ServerPeak-releases/releases/latest/download/install.sh`

## What install.sh checks

- Nothing runs until the whole script has downloaded: everything is inside one function, called
  on the last line.
- It embeds the ServerPeak root key and verifies, with `ssh-keygen`, the release key list, the
  manifest and the checksums, then the tarball for your server, before it installs anything.

## Update and uninstall

- Update from the panel (Settings → Updates) or with `sudo serverpeak update`. A backup is taken
  first, and a failed update rolls back by itself.
- `sudo serverpeak uninstall` removes ServerPeak and keeps your data;
  `sudo serverpeak uninstall --purge` deletes the data too.

## Status

These are test pre-releases (`0.2.0-beta.*`), signed with test keys. Do not use them on a
production server yet.
