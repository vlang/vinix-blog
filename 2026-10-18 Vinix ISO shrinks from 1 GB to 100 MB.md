Vinix's ISO has gone from **1 GB to about 100 MB** — roughly a 90% reduction
in download size. It still boots straight into the Vinix desktop.

The latest release's x86-64 image is **97.2 MiB**, and the arm64 image is
**112.4 MiB**. The biggest change is choosing what belongs on the installation
image and letting users download the rest when they need it.

## What came out

Firefox and its runtime are now optional downloads. X11 has moved out of the
base image too. Python, the V compiler, Oh My Zsh and Vim are also left out by
default, along with development files and other data that made the image
larger. Release binaries are stripped of debug information, and the boot image
is compressed.

You can install the applications you want after booting. The first-run app
page offers optional software, and the package manager downloads it over the
network. For example:

```sh
pkg install firefox
```

The first graphical Linux application that needs X11 installs it automatically.
There is no need to download that stack just to start the desktop.

## Vinix has its own window system

Yes, Vinix runs without X11. Its desktop and native applications use Vinix's
own window system, which manages windows, draws the interface and handles
input. X11 is an optional compatibility layer for applications that expect it.

That is why removing X11 from the ISO still leaves a graphical desktop with
native apps such as Files, Terminal and Settings. You get the desktop first,
then add browsers, development tools and other software as you need them.

The smaller ISO makes Vinix quicker to download and easier to try. Get the
[latest release](https://github.com/vlang/vinix/releases/latest), with images
for x86-64 and arm64 and instructions for QEMU and VirtualBox.
