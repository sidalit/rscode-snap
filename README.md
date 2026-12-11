<div align="center">

<img src="snap/gui/vsrustium.png" alt="VSRustium logo" width="128" />

# VSRustium

**Visual Studio Code, rebuilt as a native Rust application.**

[![vsrustium](https://snapcraft.io/vsrustium/badge.svg)](https://snapcraft.io/vsrustium)
[![Base: core26](https://img.shields.io/badge/Base-core26-2C8C3C?logo=canonical&logoColor=white)](https://snapcraft.io/core26)
![Confinement: strict](https://img.shields.io/badge/Confinement-strict-2C8C3C)
[![Maintainer: sidaliteir](https://img.shields.io/badge/Maintainer-sidaliteir-2C8C3C?logo=snapcraft&logoColor=white)](https://snapcraft.io/publisher/sidaliteir)
![Architectures: amd64, arm64](https://img.shields.io/badge/Architectures-amd64%20%7C%20arm64-2C8C3C?logo=linux&logoColor=white)

[Getting Started](#getting-started) · [Configure](#configure) · [Limitations](#limitations) · [Build](#build) · [Support](#support) · [License](#license)

Unofficial snap packaging for [VSRustium](https://github.com/rokartur/vsrustium), a port of Visual Studio Code to a native Rust application. VSRustium is not affiliated with Microsoft.

</div>

---

## Getting Started

<a href="https://snapcraft.io/vsrustium"><img alt="Get it from the Snap Store" src="https://snapcraft.io/en/dark/install.svg" width="180"></a>

```bash
sudo snap install vsrustium
vsrustium
```

Open a project under your home directory, for example `~/Projects/my-app`.

## Configure

Use the application's settings. Settings, extensions and state stay in `~/snap/vsrustium/current/.vsrustium`; there are no `snap set` options.

| Optional access | Command |
| --- | --- |
| SSH keys and configuration in `~/.ssh` | `sudo snap connect vsrustium:ssh-keys` |
| Projects on removable storage | `sudo snap connect vsrustium:removable-media` |

The snap has its own Git configuration. Set your identity in the integrated terminal with `git config --global user.name` and `user.email`.

## Limitations

- The terminal, tasks, debuggers and language servers remain confined. They can run Bash, Git, OpenSSH and programs inside the snap, but not host compilers, SDKs or shells.
- Extensions that download their own native tools must work under confinement; availability varies by architecture.
- Host Git settings, credentials and top-level hidden home directories are not accessible.
- Updates come through `snap refresh vsrustium`; the in-app update check is turned off.

## Build

```bash
git clone https://github.com/sidalit/vsrustium-snap.git
cd vsrustium-snap
sudo snap install snapcraft --classic
snapcraft pack
```

## Support

- **Installation or snap issues:** [open a packaging issue](https://github.com/sidalit/vsrustium-snap/issues).
- **Application bugs:** [report them upstream](https://github.com/rokartur/vsrustium/issues).

## License

Snap packaging: [MIT](LICENSE).
