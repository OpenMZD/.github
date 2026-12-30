<div align="center">
  <h1>OpenMZD</h1>
  <p><strong>Open-source Linux platform, SDK, and infotainment OS stack for Gen-1 Mazda Connect hardware.</strong></p>
  <p>
    <a href="https://openmzd.github.io/mzd-kit/"><strong>mzd-kit Docs</strong></a>
    &nbsp;&middot;&nbsp;
    <a href="https://openmzd.github.io/greenlight/"><strong>Greenlight</strong></a>
    &nbsp;&middot;&nbsp;
    <a href="https://github.com/OpenMZD/cprxd"><strong>cprxd</strong></a>
  </p>
</div>

> [!WARNING]
> **Active development:** `mzd-kit` and Greenlight are experimental and under active development. They are not yet ready for general public installation.

## Repositories

| Repository | What it is |
| --- | --- |
| **[`OpenMZD/mzd-kit`](https://github.com/OpenMZD/mzd-kit)** | Reusable platform for 2014+ Gen-1 Mazda Connect hardware: mainline Linux BSP, zero-brick dual-boot (`mzd-boot`), hardware daemon (`mzdd`), C/Rust SDK, desktop simulator (`mzd-vm`), and Live-USB packager (`mzd-pack`). |
| **[`OpenMZD/greenlight`](https://github.com/OpenMZD/greenlight)** | Flagship pure-Rust 60 fps infotainment OS built on `mzd-kit`, featuring instant wireless CarPlay, native FM/RDS & USB audio, Commander knob navigation, and byte-exact factory restore. |
| **[`OpenMZD/cprxd`](https://github.com/OpenMZD/cprxd)** | Standalone, head-unit-agnostic GPL-3.0 Wireless CarPlay receiver daemon written in Rust for Linux (usable as an optional sidecar on `mzd-kit` or independently on other Linux systems). |

## Architecture

- **Platform (`mzd-kit`):** Owns the Linux kernel, hardware buses (CAN/VIP, camera, audio, Bluetooth/Wi-Fi), safe dual-booting, and a stable binary `/run/mzd/*` API so any OS or language can target the hardware without duplicating board bring-up.
- **Operating System (`greenlight`):** A ground-up infotainment OS built strictly against the `mzd-kit` APIs with zero factory webviews or legacy stock code.
- **Protocol Sidecars (`cprxd`):** Independent, hardware-agnostic protocol daemons that stay cleanly separated from vehicle-specific code.

## Contributing

Every repository can be built and tested locally on macOS or Linux without car hardware using `mzd-vm` and `cprxd --sim`. Issues, hardware captures across different trims/regions, and pull requests are welcome.

---

<sub>
  <strong>Independent Open-Source Project (No Warranty).</strong>
  Licensed under GNU GPL-3.0-or-later. OpenMZD is an independent community project and is not affiliated with, endorsed by, or sponsored by Mazda Motor Corporation or Apple Inc. No proprietary firmware blobs are distributed in these repositories.
</sub>
