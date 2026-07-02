# Relynt Scoop Bucket

Public Scoop bucket for the [Relynt CLI](https://docs.relynt.com/cli/download).

## Install

After the first stable CLI release:

```powershell
scoop bucket add relynt https://github.com/getrelynt/scoop-bucket.git
scoop install relynt
```

## Upgrade

```powershell
scoop update relynt
```

## Before the first release

The Scoop manifest is published automatically when maintainers run the stable **Release** workflow in `getrelynt/relynt-cli`. Until then, install the CLI with the install script:

```powershell
irm https://artifacts.getrelynt.com/cli/install.ps1 | iex
```

## Downloads

Binaries are downloaded from [https://artifacts.getrelynt.com/cli/stable/](https://artifacts.getrelynt.com/cli/stable/), not from GitHub Releases.

## Maintenance

`relynt.json` is generated and updated by GoReleaser on each stable release. Do not edit it by hand.
