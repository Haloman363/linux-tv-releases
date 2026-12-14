<div align="center">

# Linux TV

**Turn a mini PC into a TV box for streaming, game streaming and emulation.**

[Website](https://tv.haloman.meme) &nbsp;·&nbsp; [Latest release](https://github.com/Haloman363/linux-tv-releases/releases/latest)

<img src="menu.png" alt="The Linux TV home screen: twelve large app tiles" width="800">

</div>

## About this repository

It holds the project website and the signed updates that Linux TV boxes download. The source
code is private for now, and there is no installer to download here.

| File in a release | What it is |
| --- | --- |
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
