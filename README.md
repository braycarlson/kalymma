# kalymma

<p align="center">
    <em>A screen overlay library for Windows and Linux.</em>
</p>

<p align="center">
    <a href="build.zig.zon"><img alt="zig" src="https://img.shields.io/badge/zig-0.17.1%2B-blue.svg?style=flat-square"></a>
    <a href="docs/usage.md"><img alt="platform" src="https://img.shields.io/badge/platform-windows%20%7C%20linux-blue.svg?style=flat-square"></a>
    <a href="LICENSE"><img alt="license" src="https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square"></a>
</p>

<p align="center">
    <a href="docs/usage.md"><strong>Documentation</strong></a>
</p>

<br>

kalymma provides pixel surfaces that are displayed above other windows. A surface can receive mouse and keyboard input, or pass the input through to the window below. The library can also dim a region of the screen and enumerate the monitors. The Linux backend supports X11 and the Wayland layer shell.
