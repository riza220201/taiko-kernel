# Redmi Pad 2 (taiko) kernel — Rival Abadi Kernel

A custom GKI kernel for the **Xiaomi Redmi Pad 2** (`taiko`, MediaTek Helio
G100 Ultra / MT6789), built from Google's ACK `android16-6.12` branch
(6.12.38, KMI generation 5 — the generation the device ships) with Neutron
Clang 24, gated against the device's own 409 vendor modules and 82
system_dlkm modules so every module the tablet ships loads native.

> **Status: v1.** Flashable zips and boot images are on the
> [Releases](../../releases) page. The tester's device IS a taiko — this
> kernel is validated on the hardware it ships for.

## What is in it

* **BORE 7.0.0** scheduler (KABI-packed, gendwarfksyms-stable)
* **Reflex 0.4.0** cpufreq governor
* **ADIOS 3.3.0** I/O scheduler (selectable; default unchanged)
* **Kcompressd 0.5** + **le9uo 1.14** (dormant by default) + MGLRU
* **BBRv3** congestion control as default, fq/cake queue discipline
* **mt6789_balance**: boot boost, touch floor, screen-off cap (all runtime
  tunables in `/sys/module/mt6789_balance/parameters/`)
* **`/sys/kernel/gpu`** (Samsung's SKI interface) for Scene / Franco Kernel
  Manager / DevCheck — the taiko's `ged.ko` is built without SKI, so the
  directory never appears on stock. Served from the device's own
  `mtk_gpu_hal.ko` + `mtk_gpufreq_wrapper_legacy.ko` exports.
* `ksunext` variant: **KernelSU-Next 33760** (uapi 6) + **SusFS v2.4.0**
* ntsync, TCP BBR suite, TTL targets for tethering normalisation

## Variants

| zip | what |
|---|---|
| `RedmiPad2-vanilla-*.zip` | pure kernel, no root |
| `RedmiPad2-ksunext-*.zip` | + KernelSU-Next 33760 + SusFS v2.4.0 (flash the matching manager APK from the release page) |

Both are AnyKernel3 zips (flash in recovery, keep the existing ramdisk) and
come with a prebuilt `boot.img` for fastboot flashing.

## Requirements

* HyperOS / ROM on an android16-6.12 base (the installer refuses anything
  else — a 5.10/6.1 firmware is a different KMI generation).
* Unlockable bootloader (obviously).

## The KMI discipline

Every build is gated against the tablet's shipped modules before it is
packaged: symbol CRCs (layer 1), protected-export collisions (layer 2), and
full import accounting (layer 3), for the vendor and system_dlkm sets. The
gate result is in `out/<variant>/` of every release's build; a release ships
only when all six layers are CLEAN. Two of Xiaomi's own vendor modules
(`mtk_gpu_power_throttling`, `mtk_peak_power_budget`) fail to load on the
STOCK kernel already (their CRCs disagree with the OTA's own
`mtk_gpufreq_wrapper_legacy.ko`) — that is a firmware defect, not ours, and
it is documented, not papered over.

## Building

```bash
./build.sh vanilla            # ACK + patches/series + KMI-safe fragments + brand
./build.sh vanilla --stock    # control build: pure ACK, measures the KMI alone
./build.sh ksunext            # vanilla + KernelSU-Next + SusFS
./package.sh <variant>        # AnyKernel3 zip + boot.img, with an ash self-test
```

The build shares the sibling Infinix HOT 60 Pro+ project's Kleaf workspace
(same pin, same KMI generation); `device.conf` names it. See `JOURNAL.md` for
the full reasoning and `MODIFICATIONS.md` for the modification inventory.
