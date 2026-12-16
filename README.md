<div align="center">

# Linux TV

**Turn a mini PC into a TV box for streaming, game streaming and emulation.**

[Website](https://tv.haloman.meme) &nbsp;·&nbsp; [Download the builder](https://github.com/Haloman363/linux-tv-releases/releases/latest/download/LinuxTV-Builder-x86_64.AppImage) &nbsp;·&nbsp; [Latest release](https://github.com/Haloman363/linux-tv-releases/releases/latest)

<img src="menu.png" alt="The Linux TV home screen: twelve large app tiles" width="800">

</div>

## About this repository

It holds the project website, the builder app and the signed updates that Linux TV boxes
download. The source code is private for now.

## Build your installer

Download `LinuxTV-Builder-x86_64.AppImage`, make it executable and run it (or add it with Gear
Lever, which also keeps it updated). It needs a 64-bit Linux PC with Podman. Pick your apps and
settings, then **Build ISO**. The first build downloads about 1.3 GB.

| File in a release | What it is |
| --- | --- |
| `LinuxTV-Builder-x86_64.AppImage` | The builder app |
| `linux-tv-launcher` | The home screen |
| `linux-tv-agent` | Setup and update service |
| `manifest.toml` | Version and SHA-256 of each program |
| `manifest.sig` | Ed25519 signature of the manifest |

A box installs a release only if the signature matches the key it was built with, the version
is newer and the program starts.

## Status

Early build, tested in virtual machines, not yet on real hardware.

---

<sub>Not affiliated with Bazzite, Valve or any streaming service. All names are trademarks of their owners.</sub>
