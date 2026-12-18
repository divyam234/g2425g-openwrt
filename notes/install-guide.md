# Install, build and phone-port guide

The full steps behind the short [README](../README.md): what the installer checks, the manual
install, updates, going back to stock, building from source, the phone port and recovery.

## 1. Get a root shell on the stock firmware

Every install method runs from the stock firmware's root shell, so no UART is needed. Some ISP
builds have SSH/telnet enabled with an `ONTUSER` style account. Otherwise the usual
community route is:
1. Log in to the stock web UI as admin (the password is on the sticker).
2. Export the configuration backup.
3. Decrypt it with [rajkosto's `nokia-router-cfg-tool.py`](https://gist.github.com/rajkosto/e2b2455d457cc2be82dbb5c85e22d708), which has G2425 support.
4. Enable SSH/telnet and root access, then re-encrypt and import it. Log in as `ONTUSER`,
   not `admin`: in the decrypted file, set `LimitAccount_ONTUSER` to `false` so that account
   gets a root shell instead of Nokia's CLI.

Newer firmwares use a per-device encryption that needs extra device info; see the tool's notes.

Some ISP builds (Airtel's, for one) answer on `192.168.1.1` instead of `192.168.1.254`.

The `admin` login on SSH opens Nokia's own CLI (`user>`), not a Linux shell. Its `shell`
command asks for a dynamic `Password2` that changes per device. There is no way here to
work it out, and the installer does not need it: use the configuration route above to get a
root login instead. A root shell on the stock serial console works too, but there is no
serial (UART) install path in this repo.

The stock dropbear only speaks old algorithms, so connect with:
```sh
ssh -o KexAlgorithms=+diffie-hellman-group1-sha1 -o HostKeyAlgorithms=+ssh-rsa \
    -o PubkeyAcceptedAlgorithms=+ssh-rsa <user>@192.168.1.254
```

## 2. Back up everything first

From the stock shell, copy every MTD partition to your PC and keep it somewhere safe.
`ri`, `bosa` and `romfile` hold **per-unit data**: serials, MACs, the PLOAM password and
optics calibration. Never share them or commit them.

```sh
mkdir -p backup && for n in $(seq 0 14); do
  ssh <stock-ssh-opts> <user>@192.168.1.254 "cat /dev/mtd$n" > backup/mtd$n.bin
done
ssh <stock-ssh-opts> <user>@192.168.1.254 "cat /proc/mtd" > backup/proc_mtd.txt
```

Check that `backup/proc_mtd.txt` lists `mtd2: "linux"` and `mtd4: "image1"` before you go
on. The tools refuse to run on any other layout.

## 3. What the one-line install does

**What the first line does:**
1. Downloads `install.sh` and runs it only if its SHA-256 matches the one in the line.
   `-k` is needed because the stock curl has no CA certificates. The pinned hash is
   what makes the download trustworthy, not TLS.
2. `install.sh` checks the box: the exact stock G-2425G-A flash layout (`/proc/mtd`),
   the SoC and model, that stock runs from slot A with nothing armed, and that `/tmp`
   and RAM have room. It refuses on anything unexpected, before writing anything.
   If stock runs from slot B (after an ISP update; `/proc/mtd` names slot A
   `image0` and slot B `linux`), it only downloads the tools, checks that slot A
   holds a valid stock image, and offers to make slot A the default
   (`bootflag commit-slot0`, the old flag blocks saved and printed) and
   restart. Nothing else is written. Run the same command again after the
   restart; slot A's stock may be an older version. Unplug the fibre first:
   on a live fibre the provider can write its firmware into slot B again.

   Some G-2425G-A units show 14 partitions in `/proc/mtd` (no `mtd14 "data"`)
   and keep a 24-byte boot-flag record whose "valid" words read `0x01000000`
   (issue #67). They are not supported yet. On such a unit the installer
   downloads only `bootflag`, prints `/proc/mtd`, `bootflag show` and the dry
   run of the flag change it would make, and stops. Nothing is written, not
   even the boot flags. Please post that output in issue #67.
3. It downloads `slotcompose`, `slotwrite`, `bootflag` and the factory image, each
   checked against a SHA-256 pinned inside `install.sh`.
4. `slotcompose` checks slot A and builds the slot-B image in `/tmp`. The Nokia
   bootram loader that slot B needs is copied from **your** slot A; it is never
   shipped.
5. `slotwrite` does a dry run, then asks before writing slot B (`image1`), and
   verifies the write by reading it back.
6. `bootflag oneshot-slot1` saves the original boot-flag blocks and arms **one** trial
   boot of slot B. `install.sh` prints the saved block (gzip + base64). Copy it
   somewhere safe.

   Some units come with slot A's "valid" flag clear (`image0_is_valid=0`) although
   slot A holds working stock firmware. The bootloader does not read that flag, but
   the install keeps slot A as the fallback only while it is set. On such a unit the
   installer says so, checks slot A (header and CRC) and sets that one flag
   (`bootflag mark-slot0-valid`) before it arms the trial or switches slots. The
   block it prints is the original one, from before that change.
7. It asks before rebooting (`sh i.sh -y` answers yes to both questions).

**What the second line does:** `install-from-pc.sh` downloads the release over normal
TLS and checks every file. It then serves the files on your LAN over plain HTTP, on a
port the OS picks, bound to the PC's LAN address. It prints a hash-pinned line to paste
into the stock shell, which runs `install.sh --base-url http://<pc>:<port>`. If you
give it a stock SSH user, it can run that line over SSH itself, with the old algorithms
the stock dropbear needs. Otherwise paste it. It finds the box by itself among the
PC's gateways, `192.168.1.254` and `192.168.1.1` (Airtel's builds); to name it, add
`--box ADDR` (with `curl ... | sh -s -- --box 192.168.1.1`). It needs `curl`,
`sha256sum` (or `shasum`) and Python 3.

**On Windows**, run this in PowerShell instead (no admin, nothing to install; the PC
needs internet, the box doesn't): `irm https://github.com/dtechterminal/g2425g-openwrt/releases/latest/download/install-from-pc.ps1 | iex`
(always the latest release). One
run does it all: it downloads and verifies the release, shares it on the LAN, asks
once, logs in to the stock firmware over SSH (type the stock login's password, e.g.
`ONTUSER`), runs the installer, waits for the restart and opens the OpenWrt page.
Allow PowerShell through Windows Firewall when asked. If SSH can't be used, it puts
the command on the clipboard to paste into the stock shell instead.

**Why this is safe:**
- **Slot A (stock) is never written**, and neither are the bootloader or the per-unit
  partitions (`ri`, `bosa`, `romfile`).
- **The first OpenWrt boot is a one-shot trial.** The bootloader consumes it, so the
  next restart, for any reason, starts stock again.
- **A dead-man timer** reboots the trial back to stock after **15 minutes** unless you
  confirm. Pulling the power does the same.
- **You confirm in the web UI.** Open `https://192.168.1.254/` (self-signed
  certificate), log in as `root` with an empty password, and set a password. Then
  click **Keep OpenWrt** in the dashboard banner, or under Settings → System →
  Firmware. Only then does slot B become the default. **More time** pushes the
  dead-man timer back, and **Return to stock** goes back right away.
- Before an install or a Keep changes the boot flag, the old block is saved.

After **Keep OpenWrt**, the bootloader still falls back to stock by itself after 9
failed boots in a row (see [Recovery](#recovery)).

### Release defaults

Release images behave like a stock router's LAN side, so a PC cabled to a LAN port just
works:
- LAN `192.168.1.254/24` with the **DHCP server on**. dnsmasq stays quiet if it sees
  another DHCP server. IPv6 RA/DHCPv6 are as in stock OpenWrt.
- **Fibre (GPON)**: the box can be the ONT itself. With the WAN on the fibre port
  (`pon0`) and your provider's PPPoE login set, the fibre comes up at boot; tested
  on Tata Play Fiber (Nokia OLT, PPPoE) and reported working on Airtel, see
  [GPON notes](research/gpon.md). Fibre traffic (IPv4 and IPv6) goes through the
  hardware NAT engine when flow offloading is "Hardware" (the default).
- **Replacing your provider's own ONT** with this box (for example a second G-2425G
  from another provider): under Settings → Internet → Fibre, set the identity
  override to the old unit's **ONU serial**, **Hardware Version** and **OUI** (the
  first 6 hex digits of its MAC address; its status page or label). The provider's
  TR-069 server gets the same values, and knows the unit by them. Tata Play's OLT
  registered the serial but set up no service until the hardware version matched
  too. Only one unit with that serial may be on the fibre at a time.
- **Behind another router** instead: set the LAN gateway and DNS, and turn DHCP off
  if your router serves it (Settings → Networks).
- Wi-Fi is configured but **disabled**. Turn it on under Settings → WiFi.
- SSH: the normal dropbear on port **22**, password login. Root has no password until
  you set one.

**Units with Airtel's "zero-touch" firmware** restart about every 6 minutes while
no fibre is connected. The install
takes about 2 minutes: start it right after a restart, over a cable if you can.

## 4. Manual install

The same steps by hand, with the files from a [release](https://github.com/dtechterminal/g2425g-openwrt/releases). Do §1 and §2
first. On the stock shell (replace `<tag>`):

```sh
cd /tmp
U=https://github.com/dtechterminal/g2425g-openwrt/releases/download/<tag>
F=openwrt-econet-en7528-nokia_g-2425g-squashfs-factory.bin
for f in slotcompose slotwrite bootflag $F SHA256SUMS; do curl -kfsSLO "$U/$f"; done
# verify: compare SHA256SUMS with the release page (or download it on a PC over TLS;
# on a PC, tools/release/verify.sh checks it against the release's SHA256SUMS.sig)
grep -e slot -e bootflag -e factory SHA256SUMS > s.sum && sha256sum -c s.sum
chmod 755 slotcompose slotwrite bootflag

./bootflag show                       # expect commit=0 next_active=0 active=0, records MATCH
./slotcompose --check-stock /dev/mtd2 # slot A: valid stock image + bootram trailer
./slotcompose $F /dev/mtd2 slotb.bin  # slot-B image = factory image + YOUR bootram
rm $F                                 # frees RAM

./slotwrite /dev/mtd4 image1 slotb.bin --ubi-at 0x700000           # dry run: checks only
./slotwrite /dev/mtd4 image1 slotb.bin --ubi-at 0x700000 --write   # must end with VERIFY OK

mkdir -p /tmp/save && ./bootflag oneshot-slot1 --write --save-dir /tmp/save
# copy /tmp/save/flag.blk0.bin to your PC now (the original flag block), e.g.:
#   gzip -c /tmp/save/flag.blk0.bin | uuencode -m flag.blk0.bin.gz
reboot
```

If the box has no internet, put the files on it some other way. One option: serve
them from a PC with `python3 -m http.server` and fetch them with
`curl -O http://<pc>:8000/<file>`. The SHA-256 check is what counts.

**Confirm.** Within 15 minutes, open `https://192.168.1.254/` and click **Keep
OpenWrt**. Over SSH instead:

```sh
g2425g-bootflag commit-slot1 --write --save-dir /root/flag-save
```

Until then, any restart or the dead-man timer brings stock back. On your own **dev**
builds (see §7) the timer is 10 minutes, and `touch /tmp/keepalive` resets it.

## 5. Updating

Use the release's `…-sysupgrade.bin` file with LuCI (System → Backup / Flash
Firmware) or from the shell:

```sh
sysupgrade -v /tmp/openwrt-econet-en7528-nokia_g-2425g-squashfs-sysupgrade.bin
```

The platform upgrade code runs these steps:
1. Arms a trial boot.
2. Rewrites the kernel area of slot B (validated, then verified after writing).
3. Updates the UBI root.
4. Reboots.

The first healthy boot commits slot B again by itself. If the new image doesn't come
up, the bootloader falls back to stock (slot A). Don't run `install.sh` on a box that
already runs OpenWrt. It refuses to.

## 6. Going back to stock

In the web UI: Settings → System → Firmware → **Return to stock**. It sets the boot
flags to slot A (after a dry run and a confirmation) and reboots. From the OpenWrt
shell:

```sh
g2425g-bootflag commit-slot0 --write --save-dir /root/flag-save && reboot
```

Stock in slot A was never modified. To put the original flag block back exactly, run
`bootflag restore flag.blk0.bin --write` on stock. That is the block `install.sh`
printed, or the one from `--save-dir`. On OpenWrt, use `g2425g-bootflag restore …`.
To decode the printed block, paste it into `uudecode` on stock or macOS, or into
`sed '1d;$d' | base64 -d | gunzip > flag.blk0.bin` on Linux.

## 7. Build from source

Tested on Arch-based Linux. You need the usual [OpenWrt build prerequisites](https://openwrt.org/docs/guide-developer/toolchain/install-buildsystem).

```sh
git clone https://github.com/dtechterminal/g2425g-openwrt.git
cd g2425g-openwrt

# Optional: your SSH public key makes a "dev" image (see the flavours below).
# Without it you get the same image as a release. This file is gitignored.
mkdir -p configs/files/etc/dropbear
cat ~/.ssh/id_ed25519.pub > configs/files/etc/dropbear/authorized_keys

# OpenWrt tree with the port's patches (exact commit in openwrt-patches/README.md)
git clone https://github.com/openwrt/openwrt.git openwrt
cd openwrt
git checkout -b nokia-g2425g "$(sed -n 's/^    \([0-9a-f]\{40\}\).*/\1/p' ../openwrt-patches/README.md | head -1)"
git am ../openwrt-patches/*.patch
ln -s ../configs/files files
cp ../configs/feeds.conf feeds.conf      # feeds pinned to the tested revisions
./scripts/feeds update -a && ./scripts/feeds install -a
for p in ../packages/*; do ln -s "../$p" package/; done
cat ../configs/g2425g-test.diffconfig $(ls ../configs/local.diffconfig 2>/dev/null) > .config && make defconfig
make -j"$(nproc)" toolchain/install      # the flash tools need the toolchain
cd ..

make -C tools/flash all files test         # cross-builds the tools, runs the host tests
make -C openwrt -j"$(nproc)"
```

`configs/local.diffconfig` (gitignored, optional) is a local package list appended to the config; CI never reads it.

This gives you:
- `openwrt/bin/targets/econet/en7528/openwrt-econet-en7528-nokia_g-2425g-squashfs-factory.bin`, for the first install;
- `…-squashfs-sysupgrade.bin`, for later updates;
- `tools/flash/build/mipsel/{slotcompose,slotwrite,bootflag}`, static binaries that run on the stock firmware.

For a profiling (debug) image, layer `configs/debug.diffconfig` on the test config in the `openwrt`
step above. It adds `perf` (about 3 MB more in the image), kernel perf events with the 1004K hardware
counters, and module symbols. It changes the kernel config, so it is not for releases:

```sh
cat ../configs/g2425g-test.diffconfig ../configs/debug.diffconfig $(ls ../configs/local.diffconfig 2>/dev/null) > .config && make defconfig
```

**Or build a whole release bundle** the way CI does: OpenWrt tree, pinned feeds,
config, image, then `dist/` with `install.sh` and the files it pins.

```sh
FLAVOUR=release ci/build.sh          # stages: prepare build bundle (see the script's header)
cd dist && sh install.sh --help      # install.sh in dist/ pins this build's files
```

Copy `dist/` to the box (or serve it, see §4) and run `sh install.sh --bundle .`
there. `ci/build.sh readme` puts a release's one-liners into this README.
Tagging `v*` on GitHub runs the same script in Actions and publishes the release as a
pre-release. The owner then signs it on his PC (`tools/release/sign.sh <tag>`) and promotes
it (`gh workflow run release.yml -f promote=<tag>`, which checks the signature against the
keys of the new firmware and of the boxes on the current release first); only then do boxes
see it. Details: [release pipeline](release-pipeline.md).

### Image flavours

The image's first-boot defaults depend on whether
`configs/files/etc/dropbear/authorized_keys` held a key at build time. The check is
in `/lib/g2425g/flavour.sh`, which reads the read-only image, so adding a key later
doesn't change the flavour.

- **release** (no key, what CI builds): the [release defaults](#release-defaults)
  above. No SSH runs before the normal dropbear, and the dead-man timer is 15 minutes.
- **dev** (with your key), tuned for using the box **behind an existing router** (the
  author's setup):
  - LAN `192.168.1.254/24`, with gateway and DNS `192.168.1.1`.
  - DHCP and IPv6 RA servers **off**, Wi-Fi configured but **disabled**.
  - SSH by key only: preinit SSH on port **22** from early boot, and the normal
    dropbear on port **2222**.
  - Dead-man timer 10 minutes.

In both, LuCI runs at `https://192.168.1.254/` with a self-signed certificate. **Set
a root password.** To change the defaults, edit
`configs/files/etc/uci-defaults/99-g2425g-slotb-test` before building. It runs once,
and your own settings survive later sysupgrades.

### Installing your own build

Use the manual steps of §4 with your own files: `tools/flash/build/mipsel/*` and the
factory image. Or compose on the PC with `python3 tools/compose-slot.py <factory.bin>
backup/mtd2.bin slotb.bin`, which gives the same bytes as `slotcompose`, and upload
`slotb.bin`.

## Phone port (FXS)

The image has the phone-port drivers (`en75xx-voip`, `g2425g-fxs`) and the device-tree
nodes, but **not the voice chip's firmware**: the MaxLinear PEF32001 firmware and its
DC/DC coefficient file belong to the stock firmware and are not redistributed. You copy
them from your own box once. Nothing loads the phone drivers at boot. Without the files,
only the `identify` test works, the kernel log says `DXS firmware missing`, and
Settings → Phone shows "Firmware missing".

**Get the two files: one button.** Stock slot A is still on the box, and its root
filesystem has both files. Open Settings → Phone and press **Copy the phone firmware from
this router's stock firmware** (shown while the firmware is missing). The router reads
slot A through the read-only flash device, decodes the two files from the stock
squashfs (`g2425g-dxs-extract`; the stock image uses LZMA, which the OpenWrt kernel cannot
mount) and writes them to `/lib/firmware/airoha-voice/` only if their SHA-256 matches the
known stock G-2425G-A copies. Nothing is downloaded, and nothing is written to flash
except the two files. If the phone service is enabled, it is restarted. From a shell, the
same thing is:

```
g2425g-dxs-extract              # tries mtd "linux" (slot A), then "image1"; -n = check only
```

It fails with a clear message when slot A no longer holds the stock firmware (exit 2) or
holds a different stock version (exit 3, nothing written).

**Fallback: from a Linux PC.** If the button cannot find the files (slot A overwritten),
use a stock backup, or a PC on the box's LAN (needs `python3` and an `unsquashfs` built
with the legacy LZMA compressor), with this repository checked out. Read slot A from
OpenWrt:

```
ssh root@192.168.1.254 'cat /dev/mtd2ro' > slot-a.bin        # stock slot A, ~34 MB, read-only
fxs/tools/extract-dxs-firmware.sh slot-a.bin dxs-fw            # checks the SHA-256 of both files
ssh root@192.168.1.254 'mkdir -p /lib/firmware/airoha-voice'
for f in DXS_FW.bin DXS_BBD_IBB12.bin; do
  ssh root@192.168.1.254 "cat > /lib/firmware/airoha-voice/$f" < dxs-fw/airoha-voice/$f
done
```

If you made the stock backup in [step 2](#2-back-up-everything-first),
`fxs/tools/extract-dxs-firmware.sh backup/mtd2.bin dxs-fw` works too. The files stay in
`/lib/firmware/airoha-voice/` across sysupgrades (keep.d).

**Bring the line up.** The voice service `g2425g-voice` owns the line: once the boot is
marked healthy it loads the phone drivers and starts Asterisk with `chan_en75xx` (it has a
crash-loop guard). It is off by default:

```
uci set g2425g-voice.main.enabled=1; uci commit g2425g-voice
/etc/init.d/g2425g-voice enable; /etc/init.d/g2425g-voice start
/etc/init.d/g2425g-fxs info           # stage result, firmware, loaded drivers
```

Asterisk itself is not in the image (flash space). Each release publishes it as
`voice-addon.tar`: Settings → Phone → Phone Service shows **Install voice add-on (about
7 MB)** while Asterisk is missing. The router downloads this release's add-on from GitHub
over HTTPS, checks it against the release's `SHA256SUMS`, and installs it with `apk` from
the add-on's own package index, which is signed with the same build key as the image
(`/etc/apk/keys`). It needs about 8 MB free in the overlay and takes about 7 MB. A
sysupgrade removes it. When the phone service is on, the router installs the new release's
add-on by itself after the update, once it is online, and starts the phone service again;
if that fails (three tries), the button comes back with the reason. Without
internet on the box, copy `voice-addon.tar` and `SHA256SUMS` of your release to `/tmp` and
run:

```
/usr/libexec/g2425g-voice/addon install-file /tmp/voice-addon.tar /tmp/SHA256SUMS
```

The SIP account is set up as described in the next section. The handset test (dial tone, echo, ringing)
and the bring-up log are in
[notes/research/fxs.md §9.7](research/fxs.md#97-how-to-test-and-the-owners-handset-test).
For debugging only, `/etc/init.d/g2425g-fxs load MODE` / `unload` runs single bring-up
stages, and `fxs/asterisk-test/` has a hand-made LAN-only Asterisk setup
(`g2425g-fxs-test`), which refuses to run while g2425g-voice is active.

## Phone line: SIP account and TR-069

The SIP account for the phone port lives in `/etc/config/g2425g-voice`;
the `g2425g-voice` service turns it into Asterisk's config in tmpfs (it never
touches `/etc/asterisk`) and, with `g2425g-voice.main.enabled=1`, loads the FXS
drivers (once the boot is marked healthy) and runs Asterisk on the phone line. Owner
steps: [notes/research/fxs.md §9.7](research/fxs.md). Many ISPs only hand the SIP password to their ACS,
so `g2425g-cwmp` (EasyCwmp with a G-2425G data model) can fetch it over TR-069.
It has three modes in `g2425g-cwmp.main.mode`:

- `off` (default): nothing runs, nothing listens, no firewall rule.
- `voice-only`: the ACS may read the device info and read and write only the
  voice service. Firmware download, reboot, factory reset and every other
  write are refused and logged.
- `full`: standard TR-069, but firmware download is still refused unless
  `main.allow_firmware_download=1` (an ISP image would not boot from slot B).

```
uci set g2425g-cwmp.acs.url='https://acs.isp.example/...'   # plus acs.username/password if needed
uci set g2425g-cwmp.main.mode='voice-only'
uci set g2425g-voice.main.enabled='1'
uci commit && /etc/init.d/g2425g-cwmp restart
```

To turn it off, set `mode` back to `off` and restart; `/etc/init.d/g2425g-cwmp show`
confirms that nothing listens on 7547. For a SIP account you enter yourself, leave
TR-069 off. The parameter mapping (InternetGatewayDevice and Device roots), the policy
table, the web UI API and the test procedure are in
[notes/research/voice-tr069.md](research/voice-tr069.md).

**A SIP account you enter yourself:** Settings → Phone → SIP Accounts → Add Account, with
the registrar, user, auth user and password from your provider, then Save & Apply.

**IPv6 SIP.** Some providers (Airtel, for one) reach their registrar over IPv6 only. Each
account has Advanced → **IP Version**: Automatic (the default) registers over IPv6 when the
registrar, or the outbound proxy if set, is an IPv6 address or a name with only IPv6
addresses; IPv4 and IPv6 force one. IPv6 accounts bind to the WAN's global IPv6 address
(the WAN interface, or its DHCPv6 part such as `wan_6` on PPPoE); when the provider only
delegates a prefix, which is common on PPPoE, to the router's own address in that prefix;
and to all addresses when there is none. Call audio (RTP) goes over IPv6 too. The WAN needs working
IPv6 (Settings → Internet).

**A separate voice connection.** Some providers carry voice on its own VLAN, apart from the
internet (on stock this is a second WAN connection, often called VoIP). Add that VLAN as an
interface (for an IPv6 voice network, a static IPv6 address and gateway, or DHCPv6, on the
VLAN device), then choose it in Settings → Phone → Phone service controls → **SIP
Interface** (`uci set g2425g-voice.main.wan_interface=<interface>`). Accounts then bind to
that interface's address, so their packets leave through the voice VLAN. When the provider's
SIP domain only resolves on the voice network, the router leaves it out of the incoming-call
match and matches the outbound proxy's address instead (a warning says so).

## Recovery

- **OpenWrt doesn't boot:** after 9 failed boots in a row the bootloader switches to stock
  by itself. A trial boot (first install or sysupgrade) falls back on the next reboot.
- **A trial boot that went wrong:** wait 15 minutes, or power-cycle. You're back on stock.
- **SSH from early boot (dev images):** port 22 answers from preinit on, before most of
  the system starts, so a broken init or network config can still be fixed or reflashed.
  Release images don't run it: preinit only sees the image's empty root password.
- **UART (last resort):** the second-stage bootloader (`bootram>`) can load an initramfs into
  RAM over xmodem and `jump` to it. Its TFTP/`httpd` upgrade paths flash partitions **by file
  name, including the bootloader** (`tcboot.bin`). Don't use them unless you know exactly
  what they will write. See [notes/PORT_PLAN.md](PORT_PLAN.md) (S2/S3) and
  [notes/research/bootloader-slot-logic.md](research/bootloader-slot-logic.md).

## Repository layout

| Path | What |
|---|---|
| `openwrt-patches/` | The OpenWrt tree changes (`git format-patch`), plus build instructions in its README |
| `packages/` | Extra OpenWrt packages: `luci-theme-cortex`, `luci-app-cortex` (UniFi-style UI), the FXS stack, the voice config and TR-069 client (`g2425g-voice`, `g2425g-cwmp`, `easycwmp`), client naming (`cortex-clientid`), the speed test (`cortex-speedtest`) and internet latency (`cortex-latency`) |
| `configs/` | Build config (`g2425g-test.diffconfig`, pinned `feeds.conf`) and the files overlay (first-boot defaults, early SSH, boot-count/commit logic, the slot backend for the web UI) |
| `tools/flash/` | `slotcompose`, `slotwrite`, `bootflag`, `kernelwrite`: small static C tools that build and write slot B and the boot flag, with a host test suite |
| `tools/compose-slot.py` | The PC-side twin of `slotcompose`: slot-B image = OpenWrt factory image + the bootram trailer from *your* slot A |
| `installer/` | `install.sh` (runs on the stock firmware), `install-from-pc.sh` (offline helper) and their tests |
| `ci/`, `.github/workflows/` | `ci/build.sh` builds a release (in GitHub Actions on a `v*` tag, or locally) |
| `notes/` | Port plan and research notes: bootloader slot logic, image format, hardware, GPON, FXS, UI |
| `gpon/`, `fxs/` | Offline research tools and prototypes for the fibre and phone ports |
