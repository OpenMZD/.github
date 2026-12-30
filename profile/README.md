<div align="center">
  <img src="https://raw.githubusercontent.com/OpenMZD/.github/main/profile/openmzd-mark.svg" width="76" height="76" alt="OpenMZD" />
  <h1>OpenMZD</h1>
  <p><strong>Open-source Linux platform, SDK, and infotainment OS stack for Gen-1 Mazda Connect hardware.</strong></p>
  <p>
    <a href="https://openmzd.github.io/docs/"><strong>Docs &amp; Bench Guide</strong></a>
    &nbsp;&middot;&nbsp;
    <a href="https://openmzd.github.io/mzd-kit/"><strong>mzd-kit</strong></a>
    &nbsp;&middot;&nbsp;
    <a href="https://openmzd.github.io/greenlight/"><strong>Greenlight</strong></a>
    &nbsp;&middot;&nbsp;
    <a href="https://github.com/OpenMZD/cprxd"><strong>cprxd</strong></a>
    &nbsp;&middot;&nbsp;
    <a href="https://github.com/orgs/OpenMZD/discussions"><strong>Discussions</strong></a>
    &nbsp;&middot;&nbsp;
    <a href="https://discord.gg/kSDvCh2GH"><strong>Discord</strong></a>
  </p>
</div>

> [!WARNING]
> **Active development:** `mzd-kit` and Greenlight are experimental and under active development. They are not yet ready for general public installation.

| **Greenlight OS** | **Example OS** | **`mzd-boot`** | **`mzd-vm`** |
| :---: | :---: | :---: | :---: |
| <img src="https://openmzd.github.io/greenlight/assets/screens/home-carplay.png" alt="Greenlight OS" width="190" /> | <img src="https://openmzd.github.io/mzd-kit/assets/os-pulse.webp" alt="Pulse telemetry OS" width="190" /> | <img src="https://openmzd.github.io/greenlight/assets/screens/mzd-boot-main.png" alt="mzd-boot dual-boot menu" width="190" /> | <img src="https://openmzd.github.io/greenlight/assets/screens/mzd-vm-desktop.png" alt="mzd-vm desktop simulator" width="190" /> |
| Wireless CarPlay OS | Example OS | Dual-boot &amp; factory restore | Desktop car simulator |

## Repositories

| Repository | What it is |
| --- | --- |
| **[`OpenMZD/mzd-kit`](https://github.com/OpenMZD/mzd-kit)** | Reusable platform for 2014+ Gen-1 Mazda Connect hardware: mainline Linux BSP, zero-brick dual-boot (`mzd-boot`), hardware daemon (`mzdd`), C/Rust SDK, desktop simulator (`mzd-vm`), and Live-USB packager (`mzd-pack`). |
| **[`OpenMZD/greenlight`](https://github.com/OpenMZD/greenlight)** | Flagship pure-Rust 60 fps infotainment OS built on `mzd-kit`, featuring instant wireless CarPlay, native FM/RDS &amp; USB audio, Commander knob navigation, and byte-exact factory restore. |
| **[`OpenMZD/cprxd`](https://github.com/OpenMZD/cprxd)** | Standalone, head-unit-agnostic GPL-3.0 Wireless CarPlay receiver daemon written in Rust for Linux (usable as an optional sidecar on `mzd-kit` or independently on other Linux systems). |
| **[`OpenMZD/aarxd`](https://github.com/OpenMZD/aarxd)** | *(Architecture RFC / Blueprint)* Planned standalone, head-unit-agnostic GPL-3.0 Android Auto receiver daemon in Rust (open architectural decisions, multi-device handoff design, and user requirements). |
| **[`OpenMZD/docs`](https://github.com/OpenMZD/docs)** | High-level OpenMZD repository overview and detailed Gen-1 Mazda Connect hardware bench CMU wiring guide. |

## Architecture

- **Platform (`mzd-kit`):** Owns the Linux kernel, hardware buses (CAN/VIP, camera, audio, Bluetooth/Wi-Fi), safe dual-booting, and a stable binary `/run/mzd/*` API so any OS or language can target the hardware without duplicating board bring-up.
- **Operating System (`greenlight`):** A ground-up infotainment OS built strictly against the `mzd-kit` APIs with zero factory webviews or legacy stock code.
- **Protocol Sidecars (`cprxd`):** Independent, hardware-agnostic protocol daemons that stay cleanly separated from vehicle-specific code.

## Contributing

Every repository can be built and tested locally on macOS or Linux without car hardware using `mzd-vm` and `cprxd --sim`. Issues, hardware captures across different trims/regions, and pull requests are welcome.

### AI-Assisted Development Setup

Much of OpenMZD is developed with AI coding agents. If you want to mirror the setup used to build and test these repos:

- **Model recommendation:** When in doubt, use **Gemini Neon (`xhigh`)** in [Google Antigravity](https://antigravity.google) on the **$200/mo** plan.
- **Workflow:** Run parallel coding agents under [Herdr](https://herdr.dev) on a headless Mac mini (paired with a bench CMU for hardware validation), with mobile monitoring and steering over SSH via [Heeler](https://heelerapp.com).
