# Building on Linux kernel 7.0

Date: 2026-12-01. Tested on Ubuntu 26.04, kernel `7.0.0-44-generic`.

The vendored NVIDIA 615.71.09 source does not compile against Linux 7.0. `make modules`
fails in `kernel-open` with two errors:

```
././common/inc/nv-linux.h:1280:34: error: field 'cxlds' has incomplete type
  1280 |         struct cxl_dev_state cxlds;
```

and a related `dma_buf` error from the removed `invalidate_mappings` callback.

This is an NVIDIA-side kernel-7.0 compatibility gap in 615.71.09, not a defect in this
patch series: stock 615.71.09 hits the same two errors. The `## Tested on` platform is
kernel 7.0.14 (Proxmox), whose tree differs. NVIDIA fixed both in later driver branches;
distributions backport the fixes to 615.

## Fix

Your distribution's nvidia-open kernel source ships the two buildfix patches. On Ubuntu
the `nvidia-kernel-source-615-open` package installs them under
`/usr/src/nvidia-615.71.09/patches/`:

- `buildfix_kernel_7.0-cxl_structs.patch` — the `cxl_dev_state` incomplete type
- `buildfix_kernel_7.0-dma_buf_invalidate_mappings.patch` — the `dma_buf` callback

The same directory also ships `disable_fstack-clash-protection_fcf-protection.patch`; it
targets kernels 4.x–5.12 and is not needed on 7.0.

Apply both from inside `kernel-open`, then rebuild:

```sh
P=/usr/src/nvidia-615.71.09/patches
cd kernel-open
patch -p1 < "$P/buildfix_kernel_7.0-cxl_structs.patch"
patch -p1 < "$P/buildfix_kernel_7.0-dma_buf_invalidate_mappings.patch"
cd ..
make clean && make modules -j"$(nproc)"
```

The build then completes and `modinfo` reports `615.71.09` for all five modules.

## Verified

With the fix applied the modules build and load, and P2P was verified as a full 8×8 mesh
(`nvidia-smi topo -p2p r` and `-p2p w` all `OK`) on 8× memory-modded RTX 3080 20GB
(`10de:2206`) behind PLX PEX8796 PCIe switches. The experimental switch support (the
`gbr_layout` module) was in use for the 32 GiB BAR1 resize on that platform.

The same fix also builds and loads the five modules on a second `7.0.0-44-generic`
machine with different hardware: 2× memory-modded RTX 3080 20GB (`10de:2206`) on direct
CPU PCIe root ports, **no PLX switch**. There the 32 GiB BAR1 resize uses the plain
`0x610` route (`geforce-bar1-resize`, `LAYOUT=off`, no `gbr_layout`) and `nvidia-smi
topo -p2p` reports `OK`.

### Caveat: switchless consumer Intel (Z590 / Rocket Lake)

On that second machine a byte-exact peer check (`geforce-bar1-resize`'s
`p2p-check.sh --integrity`) shows copy-engine peer transfers (`cudaMemcpyPeer`, both
directions) and SM peer **stores** pass, but SM peer **loads** return zeros — first
mismatch at byte 0. The consumer root complex appears to drop the non-posted peer-read
TLPs between its two root ports (posted writes are forwarded; non-posted reads are not).
NCCL still runs **correctly** by routing P2P through the copy engine
(`NCCL_P2P_USE_CUDA_MEMCPY=1` → `Channel 00 : … via P2P/CUMEM/CE`, all-reduce result
exact). But measured P2P all-reduce busbw is **~3.3 GB/s versus ~6.7 GB/s for
host-staged SHM** — so NCCL auto-selects SHM, and forcing P2P is a ~2× pessimization on
this topology. `iommu=pt` and ACS redirect-off were already in place; this is the CPU
root complex, not a tunable. Recorded for the hardware matrix; not a build-fix issue.
