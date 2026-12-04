<img src="logo.svg" width="96" alt="MilkFlint logo: a flint rock, half full of milk">

# MilkFlint packages

Kernel module packages (kmods) for
[MilkFlint](https://github.com/OddBlueDog/openwrt), and its AdGuard Home
updates, served with Cloudflare Pages.

MilkFlint runs its own kernel, so OpenWrt's kmod packages don't install on
it: each kmod names the exact kernel it was built for, and `apk` refuses it
on any other. This repository holds a feed for each MilkFlint release, built
from the same tree as that release's images, so its kmods match that
release's kernel exactly. Everything else (programs, LuCI apps) still comes
from OpenWrt's own feeds.

## Using it

Images that have a feed here already list it in
`/etc/apk/repositories.d/kmods.list` and trust its key, so installing a
kmod works as on OpenWrt:

```sh
apk update
apk add kmod-usb-net-rndis
```

Each feed only fits the release it was built with. After upgrading
MilkFlint, the new image points at its own feed: install any kmods you had
added again. Releases without a feed here can't install kmods; upgrade to
one that has one.

## Layout

The same as downloads.openwrt.org's, one folder per kernel:

```
targets/<target>/<subtarget>/kmods/<kernel>/packages.adb   the signed index
targets/<target>/<subtarget>/kmods/<kernel>/*.apk          the kmods
```

`<kernel>` is `<version>-<release>-<vermagic>`, for example
`targets/mediatek/filogic/kmods/6.12.115-1-<hash>/`, and serves the Flint 2
and the Zyxel EX5601-T0, which share a target and kernel. MilkFlint's
vermagic covers the kernel's patches as well as its config, so a folder
only ever fits one kernel. `feeds.tsv` lists the folders kept, newest first,
with the release each came with; the page lists them too.

## AdGuard Home

Images with AdGuard Home update it from its page (Security → AdGuard
Home), from a feed of its own, tagged `@milkflint` in apk so OpenWrt's
`adguardhome` package never replaces it:

```
packages/aarch64_cortex-a53/milkflint/packages.adb   the signed index
packages/aarch64_cortex-a53/milkflint/*.apk          the versions kept
sources/adguardhome/<version>/                       a copy of each one's source
```

Recent versions package AdGuard's official Linux arm64 release unchanged via
`package/milkflint/adguardhome` in MilkFlint's OpenWrt tree (earlier versions
were built from source); its source is AdGuard's own, at each version's tag
on [GitHub](https://github.com/AdguardTeam/AdGuardHome).
`sources/adguardhome/<version>/` keeps the release tarball, matching upstream
source tarball, Makefile and its files, and a `SOURCE.txt` of hashes.
MilkFlint is not made or endorsed by AdGuard; "AdGuard" is their trademark.

## Demo

`demo/` is MilkFlint's web interface built in its demo mode
(`pnpm build:demo` in the tree's `ui/`): the real app with a pretend router
in the browser, answering from a recording of MilkFlint's test VM, never
a real router. What a visitor changes stays in their tab until they reload.
It's served at [/demo/](https://milkflint-packages.pages.dev/demo/).

## Licences and source

Each package keeps its own licence, which its metadata names
(`apk info -a <package>`); most kmods are GPL-2.0-only, the Linux kernel's
licence, and AdGuard Home is GPL-3.0-only. Each feed's folder says where its source is, in `SOURCE.txt`:

- the kernel's patches, the mt76 Wi-Fi driver fork and MilkFlint's own
  packages are in [MilkFlint's OpenWrt tree](https://github.com/OddBlueDog/openwrt),
  at the commit (and release tag) `SOURCE.txt` names;
- Linux itself is kernel.org's release that tree pins;
- OpenWrt's package feeds are at the commits in `feeds.buildinfo`.

`config.buildinfo` is the build's configuration and `version.buildinfo`
OpenWrt's revision. This repository doesn't relicense the packages; only
its own files (this README, the page, the logo, `feeds.tsv`) are under the
GPL-2.0. `LICENSE` says which is which.

## How it is published

The feeds are made by MilkFlint's builds, signed with MilkFlint's key, and
are never edited by hand. From time to time this repository's history is
replaced with a single commit holding the feeds still kept, so it doesn't
grow with every release; older releases' feeds may be removed once few
routers still run them.
