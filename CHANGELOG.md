# Changelog

All notable changes to this project are documented here. The format is
based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [0.7.2] - 2026-11-29

Packaging only: the DKMS package on Mixtile OS. The blade driver
`openmiop-ep`, the board modules, `omi-rc` and protocol v4 are unchanged;
v0.7.2 blades work with v0.7.1, v0.7.0 and v0.6 blades.

### Added

- openmiop-dkms on Mixtile OS (github.com/mixtile-rockchip/mixtile-os,
  the images on docs.mixtile.com: Ubuntu 24.04/26.04, Debian 12/13,
  vendor kernel 6.1.172-rockchip-vendor, Rockchip U-Boot 2017.09), #34:
  - DKMS `PRE_BUILD` step `fix-host-tools.sh`: the image's kernel headers
    carry x86-64 `fixdep`/`modpost` (cross `make bindeb-pkg`), it rebuilds
    them for the blade from the sources in the headers package; a no-op
    on headers with native tools.
  - Device tree overlay `openmiop-cluster-box.dtbo`: `/pcie@fe150000`
    `compatible = "mixtile,miop-ep-rk3588"`, what the older Mixtile
    U-Boot set in a Cluster Box and Mixtile OS's U-Boot no longer does.
    Installed in `/boot/dtbo` (u-boot-menu `fdtoverlays`) only when
    `/usr/share/u-boot-menu/conf.d/mixtile.conf` exists; removed with
    the package.
- CI: DKMS install on Ubuntu 26.04, and on the kernel headers, DTB and
  boot menu config of the released Mixtile OS Ubuntu 26.04 image
  (v2026.11.09): module built, overlay in `extlinux.conf` and applied to
  the image's DTB with `fdtoverlay`. Not run on a blade yet.

## [0.7.1] - 2026-10-31

Fixes only: the Blade 3 NVMe recovery and the BMC module `omi-rc`. The
blade driver `openmiop-ep` and protocol v4 are unchanged; v0.7.1 blades
work with v0.7.0 and v0.6 blades.

### Fixed

- blade3-nvme-recover: a link drop of the M.2 NVMe shorter than `poll_ms`
  (20 ms) went unseen. Seen on a blade on 2026-10-31: the NVMe dropped its
  link by itself (no Cluster Box reset), the link was back at 2.5 GT/s
  before the next poll, but the Root Port had lost its bus numbers and
  Memory/Bus Master enable and the NVMe its BARs: nvme marked the
  controller dead, the ZFS pool on it was suspended and the node needed a
  hard reset. The module now also treats a Root Port without its bus
  number or Memory enable as a link down and runs the usual recovery
  (restore the Root Port and NVMe config, raise the speed, reset the
  NVMe). New read-only parameter `unseen` counts these cases; dmesg
  `link went down unseen (Root Port reset), recovering`.

- omi-rc: fan-in load no longer wedges the BMC side of the fabric. When
  several blades saturate one blade's switch port, BMC writes into that
  blade (gateway frames) queue behind the load, the next BMC config read
  (`LNKSTA` of the switch port) completes late, and the MT7620A root port
  did not recover from the completion timeout: the cluster was unreachable
  from outside until a BMC reboot (blade-to-blade traffic kept working).
  omi-rc now sets Completion Timeout Disable on the root port above the
  switch at load and restores the old value on unload (module parameter
  `ct_off`, default on; dmesg `omi-rc: completion timeout disabled`).
- omi-rc: a blade is dropped only after its switch port reads as down for
  `link_down_ms` (default 100, writable at runtime). Late `LNKSTA` reads
  under fan-in return 0 for up to 20 ms; omi-rc took them for a link loss
  and dropped and re-attached the blade. Short reads are logged as
  `link read as down (...) for N ms, up again`.

Tested on the Cluster Box: 3 blades into one (13.3 Gbit/s) for 30 and 60 s
with gateway pings and `nodectl` polling: no wedge, no blade dropped.

## [0.7.0] - 2026-10-24

Faster TX with less latency under load, sender side only: v0.7 blades
work with v0.6 blades and the BMC unchanged.

### Changed

- openmiop-ep: byte queue limits (BQL) on every TX queue. The driver
  kept up to 256 frames per queue (~2.3 MB at MTU 9000, ~7 ms) below the
  qdisc, so fq or fq_codel could not reorder them and latency under load
  had tails of 13-30 ms. Bytes are counted when a frame enters the driver
  ring and completed when its eDMA run is retired (sent or dropped);
  stopping the interface resets the counters. No wire or BAR change:
  works with v0.6 peers and the BMC unchanged.
- openmiop-ep: chained eDMA runs. Each TX thread builds the next run
  while the current one is on the wire and starts it at the done
  interrupt, before it retires the finished run; before, the engine
  idled for the retire and the next list build (~13 us per run). New
  module parameter `tx_chain` (on, writable at runtime) and ethtool
  counter `tx_dma_chained`. A run now advances only the heads of the
  peers it went to. No wire or BAR change.
- openmiop-ep: at most 16 frames per eDMA run (was 32), module parameter
  `tx_batch` (1-32, writable at runtime). With chained runs this halves
  the BQL limit (~288 KB per queue): on two blades one TCP stream 8.5
  instead of 8.0 Gbit/s, eight streams 11.8 Gbit/s, ping under that load
  ~1.2 instead of ~1.4 ms on average.

### Fixed

- openmiop-ep: a run retired after a peer came up again could overwrite
  that peer's freshly reset ring head with the head from before the
  reconnect (the run advanced every peer's head, not only those it went
  to). Part of the chained-runs change above.

## [0.6.1] - 2026-10-20

The Blade 3 board modules move here; the drivers are the same as in
0.6.0.

### Added

- `drivers/blade3`: the Blade 3 board modules `blade3-leds` (RTL8125 port
  LEDs) and `blade3-nvme-recover` (M.2 NVMe back after a Cluster Box
  PERST#), moved here unchanged from mixtile-talos (`artifacts/openmiop`),
  so that one source release has everything the Talos extension builds.
- CI: openmiop-ep and the board modules compile against Linux 6.18 (the
  Talos kernel series).

## [0.6.0] - 2026-10-20

Blade-to-blade throughput: one TCP flow 7.8-8.0 Gbit/s between two v0.6
blades (5.0-5.5 with v0.5). Protocol v4 framing unchanged; the new
checksum offload is a per-connection feature, so v0.6 blades mix with
older ones. `omi-rc` (BMC) is the same as in v0.5.2.

### Changed

- `openmiop-ep`: the TX threads and the eDMA done interrupts run on the
  biggest cores (`arch_scale_cpu_capacity`; the Cortex-A76 on RK3588),
  or on `tx_cpus`. The scheduler put them on the A55 as often as not; with
  them on the A76 one flow went from 5.0-5.5 to 6.6-7.1 Gbit/s on all 12
  pairs (set by hand on the lab).

### Added

- P2P checksum offload (`OMI_FEAT_CSUM`, slot flag `OMI_SLOT_CSUM`): the
  netdev announces `NETIF_F_HW_CSUM`; a frame for a single blade that
  offered the feature keeps its partial TCP/UDP checksum (start/offset in
  the slot header), the receiver hands it on as `CHECKSUM_PARTIAL`.
  Gateway frames, floods and older peers get the checksum completed as
  before. `do_csum` was ~11 % of the sender's CPU time. Parameter
  `p2p_csum` (default on). Negotiated: older blades are unaffected.
  A frame already mapped for a peer that came back without the feature
  is dropped (counted in `tx_peer_gone_drops`) rather than sent with a
  partial checksum.

### Tested

On the Cluster Box, Talos v1.14.2, two blades on v0.6 and two on v0.5.0
with the TX threads pinned by hand, a loaded Cozystack cluster on top:

- One TCP flow: v0.6 <-> v0.6 7.82-7.98 Gbit/s; v0.6 <-> v0.5 5.9-7.2.
  Four flows: 11.1-11.3 Gbit/s (10.0-10.5 without the offload).
- Integrity with sha256 / per-datagram hashes: 4 GiB TCP over IPv4 and
  IPv6 in both directions, UDP 24-8900 B datagrams over IPv4 and IPv6,
  pod to pod over Kube-OVN Geneve (inner checksum partial), pod to
  ClusterIP, and a NodePort download through the BMC gateway where the
  forwarding blade completes the checksum and the workstation NIC checks
  it: all identical, `InCsumErrors` 0 on every host.
- One hour soak with iperf3 load and 1 GiB integrity loops alongside
  (v0.6<->v0.6, v0.6<->v0.5, pod -> ClusterIP over Geneve, through the BMC
  gateway): 1 232 transfers identical, no driver messages, DRBD clean.

## [0.5.2] - 2026-10-19

Fix for the Cluster Box module `omi-rc` on ClusterBox firmware with
OpenWrt 25.12 (Linux 6.12). The blade driver is unchanged (same as 0.5.0)
and protocol v4 is unchanged.

### Fixed

- `omi-rc` enables memory and bus mastering on every PCIe bridge between a
  blade and the root port (the ASM2824 upstream and downstream ports) when
  it attaches the blade. On Linux 6.12 nothing else does: no driver binds
  the bridges and they stay at COMMAND 0000, so the switch rejected every
  state write of the blades towards the BMC (`UnsupReq` in DevSta), blades
  logged `RC push mode: state at ...` every second and omi0 had no peers.
  On Linux 5.15 (firmware v0.3.0) the bridges were already enabled, so
  nothing changes there.

## [0.5.1] - 2026-10-14

Build fix only; nothing changes at run time (blade driver identical to
0.5.0).

### Fixed

- `omi-rc` builds with Linux 6.1 and later (`netif_napi_add()` lost its
  weight argument), for ClusterBox firmware on OpenWrt 25.12 (Linux 6.12).

## [0.5.0] - 2026-10-14

OpenMIOP Stack v0.5.0 (with mixtile-talos v0.5.0 and ClusterBox firmware
v0.3.0). Protocol v4 unchanged; the new feature is negotiated.

### Added

- Gateway zero-copy (`OMI_HDR_GW_ZC`, slot flag `OMI_GW_ZC`): a pulling
  blade reads unicast frames from the Cluster Box's stack straight from
  the skb; `omi-rc` no longer copies them into the pull ring. The frame's
  32-bit bus address goes in the slot header's `mask` field; the skb is
  freed when the blade's `rc_tail` passes the slot. Broadcast, multicast
  and blade-to-blade relays are still copied. Parameters `zc` (`omi-rc`)
  and `gw_zc` (blade), counter `rx_gw_zc`. Negotiated: older blades and
  BMCs keep the copy path.

## [0.4.0] - 2026-10-13

Stable release of OpenMIOP Stack v0.4.0 (with mixtile-talos v0.4.0 and
ClusterBox firmware v0.2.0). Same code as 0.4.0-rc.2; this entry sums up
0.4.0-rc.1 and 0.4.0-rc.2. Protocol v4 unchanged; gateway pull is
negotiated, so v0.3.x blades and BMCs keep working with v0.4.0.

### Added

- Gateway pull (`OMI_HDR_GW_PULL`): blades read Cluster Box to blade
  gateway frames from BMC memory with an eDMA read channel; LAN -> blade
  through the BMC 92 -> 193-198 Mbit/s, BMC -> blade 130 -> 189-204
  Mbit/s. Module parameters `gw_pull` (blade) and `pull` (`omi-rc`).

### Fixed

- False peer stalls under load and the gateway v2 reconnect deadlock that
  could cut a blade off the gateway (0.4.0-rc.2).
- `omi-rc` writes the credit when it resyncs a blade's gateway ring, logs
  a warning, counts `rx_fifo_errors` (0.4.0-rc.2).

### Known

- When a blade reconnects, `omi-rc` may log two harmless
  `gateway ring head ..., tail ...: resync` warnings (a stale head from the
  previous connection in its ring area); the credit write keeps the ring
  moving.

## [0.4.0-rc.2] - 2026-10-13

Fixes found in the v0.4.0-rc.1 gateway soak. Part of OpenMIOP Stack
v0.4.0-rc.2 (with mixtile-talos v0.4.0-rc.2 and ClusterBox firmware
v0.2.0-rc.2). Protocol unchanged (v4).

### Fixed

- False peer stalls under load: `peers_poll()` called a peer stalled
  when its queue looked full and the tail did not move between the two
  reads of one pass, but the TX thread picks up credit as well, so
  under load a healthy peer looked stuck. After 100 ms its frames were
  dropped; having read everything already, it never returned credit
  again, and only a reconnect 2 s later cleared the stall. Progress is
  now counted against the tail seen at the last pass, and an empty ring
  counts as alive. Seen on P2P peers (hundreds of stalls and
  reconnects) and on the gateway.
- Gateway v2 (blade -> BMC ring in BMC memory): a blade no longer
  reconnects to the RC like to a blade. That reconnect sent a blade
  connect line into the RC's ring area (into slot 0) and came back up
  with head 0 against the RC's old tail, so the ring looked full
  forever: the blade lost the gateway (LAN, internet, DNS, NTP over
  omi0) and logged "peer 7 stalled, connecting again" every 2 s until
  `omi-rc` was reloaded. Found on v0.4.0-rc.1 with ClusterBox firmware
  v0.2.0-rc.1 under long blade -> LAN uploads. When the RC peer comes
  up again it continues at the RC's credit.
- `omi-rc`: when it resyncs a blade's ring (head out of range), it
  writes the new credit to the blade at once, logs a warning and counts
  `rx_fifo_errors`.

## [0.4.0-rc.1] - 2026-10-13

Gateway pull: blades read Cluster Box to blade gateway frames with their
eDMA instead of the BMC writing them over MMIO. Part of OpenMIOP Stack
v0.4.0-rc.1 (with mixtile-talos v0.4.0-rc.1 and ClusterBox firmware
v0.2.0-rc.1). Protocol stays v4; the feature is negotiated.

### Added

- `OMI_HDR_GW_PULL` (header feature), `omi_ctl.gwp_ring_lo/hi` and slot
  flag `OMI_GW_PULL`: `omi-rc` keeps each blade's RC->EP slots in its
  own memory and writes only the slot header and head into the blade's
  BAR; the blade copies the frame with an eDMA read channel. See
  `docs/push-mode.md`.
- `openmiop-ep`: module parameter `gw_pull` (default on); counters
  `rx_gw_pulls`, `rx_gw_pull_errors`.
- `omi-rc`: module parameter `pull` (default on); "gateway pull" in the
  `node N active` line.

### Tested

On the lab Cluster Box (BMC on firmware v0.1.1 with this `omi-rc`
loaded by hand, .108 on a mixtile-talos test image with this driver,
the other three blades on mixtile-talos v0.3.0), measured at the same
time against a v0.3.0 blade:

| | gateway pull | v0.3.0 (MMIO) |
| --- | --- | --- |
| BMC -> blade, iperf3 on the BMC | 204 Mbit/s | 130 Mbit/s |
| LAN -> blade through the BMC (NAT, flow offloading) | 141-145 Mbit/s | 92-95 Mbit/s |
| Internet -> blade | 152-155 Mbit/s | 97-106 Mbit/s |
| Blade -> LAN | 264-272 Mbit/s | 267-276 Mbit/s |

444 158 frames pulled, 0 pull errors, 0 bad lengths. Blades on v0.3.0
kept working with this `omi-rc` (MMIO path).

## [0.3.1] - 2026-10-12

Patch release for the BMC module. The blade driver is unchanged from
0.3.0. Part of OpenMIOP Stack v0.3.1 (with ClusterBox firmware v0.1.1;
mixtile-talos v0.3.0 stays current).

### Fixed

- `omi-rc`: the control thread no longer keeps the BMC load average at
  1.0. It slept between passes with `usleep_range()`, which is an
  uninterruptible (D state) sleep; it now sleeps in `TASK_IDLE` for the
  same 1-2 ms.

### Tested

On the lab Cluster Box (firmware v0.1.0-rc.6 with this `omi-rc` loaded
by hand, four Blade 3 on mixtile-talos v0.3.0): `[omi-rc]` in `IW`
instead of `DW`, load average 1.08 -> 0.27 within 2 min; all four blades
active 1.7 s after `insmod`; `omi0` ping between all blades and the BMC;
`nodectl reset` of a blade: released, link down 28 ms later, active
again 10.9 s after, node Ready in 57 s.

## [0.3.0] - 2026-10-12

First stable release of push mode. Same code as 0.3.0-rc.2. Part of
OpenMIOP Stack v0.3.0 (with mixtile-talos v0.3.0 and ClusterBox
firmware v0.1.0).

### Tested

On the lab Cluster Box (four Blade 3 on Talos v1.14.2 with
mixtile-talos v0.3.0-rc.1, BMC on ClusterBox firmware v0.1.0-rc.6):

- Cluster Box boot with `omi-rc` loaded by the firmware init: module
  loaded at 45.1 s, all four blades active at 46.7 s; the blades' DNS
  through the BMC gateway answered again the same second; NVMe live on
  all four blades, etcd 3/3, no faulty DRBD resources.
- Blade reset with `nodectl` 2.0-3: released, link down 32 ms later,
  blade active again 14.5 s after the reset, node Ready in ~46 s.
- iperf3 over `omi0`: one TCP stream 4.3-5.1 Gbit/s on all 12 ordered
  pairs with no retransmits; 4 streams 8.1 Gbit/s; bidirectional
  4 streams 6.9 + 7.0 Gbit/s; four senders at once (ring), 4 streams
  each, 25.0 Gbit/s total.

## [0.3.0-rc.2] - 2026-10-12

Cluster Box module fix only: `omi-rc` activates the blades right after
a Cluster Box boot. Blade driver and userspace helper are the same as
in 0.3.0-rc.1. Part of OpenMIOP Stack v0.3.0-rc.2.

### Fixed

- **`omi-rc` loaded at boot activated the blades only ~5 min later.**
  32-bit jiffies starts 300 s before it wraps, and the first link
  sample and the rescan of each port waited for a deadline of 0, which
  only passes at that wrap. Loaded by the firmware init at 45 s, the
  module left the blades alone until ~300 s: P2P between blades was
  fine (they reconnect without the BMC), but the BMC gateway (default
  route, DNS, NTP of the blades) was down. Seen after flashing
  ClusterBox firmware v0.1.0-rc.5 on 2026-10-12. Both deadlines now
  start at load time.

## [0.3.0-rc.1] - 2026-10-11

Blade driver and a new Cluster Box kernel module. Wire format between
blades is still protocol v4; the userspace helper `openmiop-rc` is the
same as in 0.2.0-rc.2. Part of OpenMIOP Stack v0.3.0-rc.1.

### Added

- **Blades keep the fabric up without the Cluster Box.** After a fabric
  reset (Cluster Box reboot) a blade enables its BAR itself and the
  blades reconnect P2P to each other through hello lines in their BARs,
  ~12 s after the link reset and before the BMC side runs again.
  Verified on hardware after Cluster Box reboots on 2026-10-08,
  2026-10-09 and 2026-10-11.
- **Push mode** (PR #8): the Cluster Box never reads a blade BAR. The
  blade marks its config space (Subsystem ID `4f4d:0001`) and writes
  its state into the Cluster Box's memory; the Cluster Box only writes
  into blades. See [docs/push-mode.md](docs/push-mode.md). A push-mode
  blade still works with the userspace helper.
- **`omi-rc`, the Cluster Box side as a kernel module** (replaces
  `openmiop-rc`; do not run both). Watches the switch port links,
  restores the blades' config space, makes push-mode offers, publishes
  the peer table, provides the BMC's `omi0` (same MAC as the helper) and
  takes `nodectl`'s release through
  `/sys/module/omi_rc/parameters/release`. Built and packaged by the
  ClusterBox firmware (`kmod-omi-rc`). Tested on the Cluster Box: all
  four blades active 1.6 s after loading, no P2P interruption, a blade
  reset by `nodectl` with release first.
- **`openmiop.init` starts `omi-rc` when it is installed**
  (`/lib/modules/<kernel>/omi-rc.ko`) and falls back to the helper if
  it is missing or does not load; `touch /etc/openmiop.use-helper`
  forces the helper. `stop` unloads the module.

### Fixed

- **A peer that stalls right after it connects is dropped for good.**
  A sender marks a peer stalled when one of its queues stays full for
  100 ms, and only new credit cleared that. After a blade reboot its
  peers sometimes saw no credit in the first 100 ms and dropped every
  frame to it until it was reset again (seen 2026-10-11). A peer that
  stays stalled for 2 s is now connected again with a new token; it
  stays stalled until it acks. New counter `ctl_stall_reconnects`, log
  `peer N stalled, connecting again`. Verified on hardware: recovered
  in 2 s during a blade upgrade. Why the rebooted blade gives no credit
  in its first 100 ms is still open.

## [0.2.0-rc.2] - 2026-10-08

Cluster Box helper only: the blade driver is the same as in rc.1, wire
format still protocol v4. Part of OpenMIOP Stack v0.2.0-rc.2.

### Fixed

- **Cluster Box fabric outages when a blade's link drops.** A BAR read
  by `openmiop-rc` in flight while a blade's link goes down stops the
  MT7620A root complex (config reads return 0, then hang) until the
  Cluster Box reboots, and that reboot resets the whole fabric. The
  switch itself is not reset: the other blades keep their P2P links.
  The helper now:
  - takes the link state from Data Link Layer Link Active of the
    blade's switch port (answered by the switch, never sent over the
    blade link) and sends no request to a blade unless that bit has
    been set for 1.5 s; it stops the moment the bit clears;
  - after a leave, probes the blade again only once its link dropped
    and came back (30 s fallback);
  - honours a release from `nodectl` before a reset pulse or power cut
    (`/var/run/openmiop-release.<switch port>`, deleted as the ack);
  - uses the cached DEVCAP of each blade for the common MPS, rescans
    the bus only when an empty switch port has its link up, polls an
    idle gateway every 10 ms after a fresh link sample;
  - timestamps its log, and dumps link and AER status of the root and
    switch ports on link loss or an unannounced reset.

  Tested on the Cluster Box: graceful reboots with the helper running
  (4 of 4), hard resets with a release first (2 of 2: by hand and with
  nodectl). A blade that loses power or crashes without a release can
  still hit a read in flight; removing BAR reads from the BMC side
  altogether is the follow-up.

## [0.2.0-rc.1] - 2026-10-08

Interrupts, multiqueue (RSS) and two eDMA channels. Wire format still
protocol v4: the new features are negotiated per connection, so v0.1
blades and the BMC helper keep working with v0.2 blades. Part of
OpenMIOP Stack v0.2.0-rc.1.

### Added

- **TX completion interrupt.** eDMA runs end with the done interrupt of
  their channel (line `dma<c>`) instead of a busy-wait: the TX thread
  slept ~92 % of a core away before, ~13-18 % per channel now
  (`tx_irq=0` restores polling).
- **RX doorbell (interrupt-driven RX).** After its frames and head
  writes, the sender's eDMA writes one word into a 64 KiB window of the
  receiver's BAR that an inbound iATU region maps onto the GIC ITS
  translater, so the write raises an MSI on the receiver and NAPI runs
  there. The receiver creates one ITS vector per possible sender bus
  (DeviceID = requester ID through the controller's `msi-map`) and per
  queue. The ctl thread then polls only every 1-2 ms (gateway ring,
  lost doorbells): `omi-ctl` ~6 % -> ~1 % of a core. Needs Linux 6.10+
  and the GIC ITS; otherwise, or with `rx_doorbell=0`, RX is polled as
  before.
- **Multiqueue / RSS.** `queues=` (default 4; a power of two, at most
  one per CPU) queue pairs. The stack picks the TX queue from the flow
  hash, so a flow stays on one queue; each eDMA write channel (2 on
  RK3588) has its own thread and serves half of the queues, so both run
  in parallel. The receiver splits each sender's ring area into one
  ring per queue, has one NAPI context and one doorbell vector per
  queue, and pins (as a hint) queue q's vector to the q-th fastest CPU
  (the A76 cores). The flow hash travels in the slot header and becomes
  the skb hash (RPS/RFS). `ethtool -l` shows the queues, `ethtool -S`
  `rx_q<n>_packets`.
- `ethtool -S`: `tx_dma_irq_lost`, `tx_doorbells`,
  `ctl_doorbell_windows`.

### Changed

- Protocol (still v4 framing, `OMI_FEAT_*`): the sender announces
  `features` and `nq` with its connect token; the receiver offers its
  doorbell (`db_off`, `db_data`) and the same `nq` with its ack, plus a
  head and a credit word per queue. All in the existing 64-byte
  producer and credit lines. Pairs that do not agree use one ring with
  all slots; frames that can reach such a peer (and floods, multicast,
  the gateway) always take queue 0.
- Inbound iATU: the BAR match moved from region 0 to region 1; region 0
  is the doorbell window (the lower region wins where they overlap).
- Locking: one lock per TX queue, `tx_lock` for peer state only, a
  separate lock for the gateway TX ring; statistics per queue/channel.

### Tested

On the lab Cluster Box: four Blade 3 on Talos v1.14.2 (6.18.54) with
this driver (mixtile-talos development builds), BMC on ClusterBox
firmware v0.1.0-rc.3, MTU 9000, all links Gen3 x2, a loaded Cozystack
cluster (Cilium, DRBD) on top:

- Every ordered pair, 4 TCP streams: 7.9-8.4 Gbit/s (two pairs ~4.3-4.7
  when the four flows hashed onto one or two queues). With one queue
  (development build with the interrupts, same cluster, Gen3 x2):
  4.3-4.4 Gbit/s; rc.2 one stream on Gen3 x2: ~5 Gbit/s.
- Ring of four senders at once, 4 streams each: 22.2 Gbit/s total
  (rc.2: 11.7).
- One TCP stream: 4.1-4.8 Gbit/s, about as before (one flow = one queue
  = one eDMA channel).
- No driver errors or drops (`tx_dma_errors`, `rx_resyncs`,
  `rx_bad_len`, `tx_dma_irq_lost`: 0).
- Rolling upgrades with mixed peers (rc.2 polled <-> dev doorbell, one
  queue <-> four queues) during the rollout; BMC reboot (firmware
  update) and hard resets of all four blades afterwards: all twelve
  directions came back with 4 queues and doorbells.
- Debian/Ubuntu: module builds and the DKMS package installs in CI
  (6.1, 6.12, Ubuntu kernels); not run on hardware with v0.2 (on 6.1
  kernels the doorbell is compiled out, RX is polled).

### Known limitations

- A single flow is limited to one queue and one eDMA channel (~4.7
  Gbit/s here); TX waits for the done interrupt and a thread wakeup
  between runs.
- No checksum or GSO offload yet; fixed 10 KiB slots (64 per queue with
  4 queues).
- A BMC reboot takes the whole fabric down for minutes (the BMC is the
  PCIe root and resets the switch). On the lab cluster DRBD 9.3.4
  deadlocked afterwards (`__drbd_md_sync` waiting on md_buffer) until
  every node was rebooted; this is outside the driver.

## [0.1.0-rc.2] - 2026-10-06

Driver fix and packaging release. Protocol v4 is unchanged; the BMC
helper source is unchanged. Part of OpenMIOP Stack v0.1.0-rc.2.

### Added

- `openmiop-dkms` Debian package for Debian 12/13 and Ubuntu 22.04/24.04
  (arm64, kernel 6.1 or newer): DKMS builds the module for the running
  kernel, `openmiop.service` brings up `omi0` from `/etc/openmiop.addr`,
  the vendor `load-miop.service` is disabled. Finds the Mixtile vendor
  headers by itself. CI installs the package in each of these
  distributions and checks that the module builds for its kernel.

### Changed

- Release assets have one naming scheme and no build leftovers:
  `openmiop-dkms_<version>_all.deb`,
  `openmiop-<version>-clusterbox-bmc-mipsel.tar.gz` (helper, `omi-peek`,
  init script), `BUILD-INFO.txt`, `SHA256SUMS`.

### Fixed

- Peers could stay "connecting" after the BMC re-enumerated the fabric
  and the endpoint BAR addresses moved (seen on hardware when blades were
  removed and new ones added: four blades → two → three → four). A
  receiver answered a connect through its outbound window to the peer's
  *old* BAR address, so the ack was lost (or landed in whichever node
  now owned that address), and a repeated connect with the same token
  was never acked again. Traffic in that direction fell back to the slow
  BMC gateway. Now:
  - acks and credits wait until the window points at the peer's current
    BAR (`ack_ok`, cleared when the peer leaves, set when the new peer
    table entry has been programmed);
  - a sender that gets no ack for 2 s connects again with a new token,
    which the receiver acks as a new connection (recovers from any lost
    ack). Counted in `ethtool -S` as `ctl_connect_renew`.
  rc.1 workaround (no longer needed): `touch /var/run/openmiop-reenumerate`
  on the BMC.

### Tested

- Four Talos blades on this driver: rolling upgrade, then BARs moved on
  purpose twice (graceful shutdown of one blade + BMC re-enumeration, and
  its return): all 12 peer directions reconnected without the workaround.
- DKMS package built and installed in Debian 12/13 and Ubuntu 22.04
  (HWE)/24.04 arm64 containers (CI); no Debian/Ubuntu hardware run in rc.2.

## [0.1.0-rc.1] - 2026-10-06

First release candidate of openmiop: Ethernet (`omi0`) over the PCIe
fabric of the Mixtile Cluster Box. Mixtile Blade 3 (RK3588) boards are
PCIe endpoints behind the ASM2824 switch; the MT7620A BMC is the root
complex. Part of OpenMIOP Stack v0.1.0-rc.1 (protocol v4).

The driver source (`drivers/openmiop/`) is identical to commit `a7a8177`,
the build that was hardware-tested on Debian and Talos below.

### Added

- Endpoint driver `openmiop-ep.ko` for the RK3588 PCIe3 controller
  `fe150000` (platform driver, programs DBI/iATU/eDMA directly; PCI ID
  `1d87:4f4d`, one 16 MiB 64-bit prefetchable BAR, link Gen3 x2).
  Builds unchanged for the Mixtile vendor kernel 6.1.99 (Debian) and
  6.18.54-talos.
- Protocol v4:
  - any number of endpoints behind the switch (up to 8 nodes, 4 receive
    rings per BAR in this layout);
  - node index = switch slot, stable across reloads and reboots;
  - peer discovery: the BMC publishes a peer table (epoch, BAR address,
    MAC) into every BAR; full mesh between blades;
  - write-only endpoint-to-endpoint control (connect tokens, acks and
    credits are posted writes; no endpoint reads a peer);
  - per-node epochs; the BMC session is bound to the epoch it activated.
- Stable MAC address derived from the SoC serial number in the device
  tree (locally administered); random only without a serial number.
- Data path: eDMA writes from the sender's DRAM into the peer's BAR
  (payload never crosses the BMC); scatter-gather, pipelined TX with
  two alternating eDMA lists; NAPI + GRO RX; `ethtool -S` counters.
- L2: unicast by peer table and learned source MACs, broadcast and
  multicast to all members, unknown-unicast flooding, BMC relay for
  peers still connecting. ARP, IPv4, IPv6 ND and multicast.
- Jumbo frames: MTU up to 9246; 9000 used everywhere, including the BMC.
- BMC helper `openmiop-rc` (freestanding MIPS32 soft-float) and
  `/etc/init.d/openmiop`:
  - restores BAR0, Memory Space + Bus Master and one common MPS for all
    endpoints;
  - re-enumerates from the PCIe root port when an endpoint has no BAR
    address (bridge windows are sized at first assignment), at most
    once a minute, after quiescing P2P traffic;
    `/var/run/openmiop-reenumerate` forces one;
  - relays gateway frames by MAC; TAP `omi0` on the BMC, 10.20.0.1/24.
- `omi-peek` BAR diagnostic for the BMC.
- Scripts: `matrix-test.sh` (all-pairs ping/jumbo/IPv6), `bench.sh`
  (iperf3 + SHA-256 transfers), Debian systemd unit and start script.
- CI: helper built with `gcc-mipsel-linux-gnu`, module compile check
  against upstream `linux-6.1.y`; tagged builds publish the helper with
  `BUILD-INFO.txt` and `SHA256SUMS` as release assets.

### Changed

- Protocol v3 (two fixed endpoints) replaced by v4; v3 and v4 members
  do not interoperate. The helper only activates endpoints whose header
  says version 4.

### Fixed

- MPS mismatch after a rescan (TLPs over 128 B dropped): the helper
  enforces one MPS.
- Host link reset left BAR0 at 1 GiB and stale iATU targets: the driver
  restores the resizable-BAR size and every iATU region.
- BMC completion-timeout wedge during back-to-back reloads: leave
  handshake on unload/reboot/poweroff (`.shutdown`), quiet periods
  after detach, config-space liveness check before MMIO.
- Lockless TX queue read (oops), RCU stall under sustained TX, PHY GRF
  mapping too small (oops).
- Stalled-peer detection missed the queue-stopped case; frames for a
  stalled peer are no longer relayed through the gateway.
- Re-enumeration started at the switch instead of the root port, which
  left the root window too small for a fourth blade.

### Tested

Cluster Box with four Blade 3: blade160, blade173 (Debian 12, vendor
6.1.99), two Talos v1.14.2 (6.18.54-talos) nodes, plus the BMC — five
members on one segment. All endpoint links 8 GT/s x2, MTU 9000.

| Test | Result |
| --- | --- |
| Debian ↔ Debian TCP, 1 stream | 8.03-8.26 Gbit/s each way, 0 retransmits |
| Debian ↔ Debian bidirectional | ~7.9 + 7.9 Gbit/s; 10 min soak 7.96 + 7.96 |
| Debian ↔ Debian 4 / 8 streams | ~7.4 Gbit/s |
| Debian → Talos / Talos → Debian | 6.4-6.6 / 7.4-7.5 Gbit/s |
| Talos ↔ Talos | 6.48 / 6.73 Gbit/s, bidirectional 4.45 + 4.51 |
| SHA-256 transfers | 1 GiB Debian↔Debian both ways, 1 GiB Debian→Talos, 512 MiB Talos→Debian and Talos→Talos: identical |
| Five-member matrix | ping + jumbo between all members, TCP to Talos apid, IPv6 `ff02::1` |
| Idle cost | 0.6-0.8 % of 8 cores; RTT 0.3 ms busy / 0.86 ms after idle |
| Recovery | reload under load, 8 back-to-back reload cycles, peer reboot, link disable/enable, interface down under load, BMC re-enumeration (forced, shrink, growth) |
| BMC gateway | ~12 Mbit/s blade→BMC, ~88 Mbit/s BMC→blade |

The release helper binary (CI build of this source) ran on the BMC with
all four endpoints; the Debian module built from this source repeated
8.40 / 8.20 Gbit/s with identical SHA-256.

### Known limitations

- RX is polled by a kthread (20-50 µs busy, 200-400 µs idle);
  interrupt-driven RX (GIC ITS doorbell or vendor-defined message) is
  not implemented or tested.
- No multiqueue / RPS / XPS work; one TX queue, one NAPI context.
- TX polls the eDMA done bit: one core busy while sending.
- Talos receives ~20 % slower than Debian in these tests (6.4 vs 8.0
  Gbit/s); not investigated.
- The BMC gateway is management-grade (~12 Mbit/s towards the BMC).
- Root-port re-enumeration pauses all P2P traffic ~1-2 s when an
  endpoint appears without an address. An endpoint that crashes without
  the leave handshake can race a BMC read and wedge the fabric until the
  BMC reboots (not tested on purpose).
- Debian: no prebuilt module (the vendor headers are only in the
  Mixtile image); build on the blade.
- Not hardware-tested: more than four blades, slot orders other than
  this box, MPS other than 128/256, helper restart under load with four
  endpoints.

[Unreleased]: https://github.com/roysbike/pcie-ep-net/compare/v0.3.0-rc.2...HEAD
[0.3.0-rc.2]: https://github.com/roysbike/pcie-ep-net/releases/tag/v0.3.0-rc.2
[0.3.0-rc.1]: https://github.com/roysbike/pcie-ep-net/releases/tag/v0.3.0-rc.1
[0.2.0-rc.2]: https://github.com/roysbike/pcie-ep-net/releases/tag/v0.2.0-rc.2
[0.2.0-rc.1]: https://github.com/roysbike/pcie-ep-net/releases/tag/v0.2.0-rc.1
[0.1.0-rc.2]: https://github.com/roysbike/pcie-ep-net/releases/tag/v0.1.0-rc.2
[0.1.0-rc.1]: https://github.com/roysbike/pcie-ep-net/releases/tag/v0.1.0-rc.1
