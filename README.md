# OpenWrt Raspberry Pi 4 Bluetooth packages

OpenWrt packages for the Raspberry Pi 4 Model B onboard Bluetooth controller
(CYW43455 / BCM4345C0), plus a LuCI Bluetooth manager and its audio and pairing
dependencies.

## Packages

| Directory | Package and purpose |
| --- | --- |
| `kmod-bt-bcm-uart` | Builds the out-of-tree `btbcm` and `hci_uart` modules as `kmod-bt-bcm-uart` for the bcm27xx target. |
| `brcm-bt-firmware-4345c0` | Installs `BCM4345C0.hcd` under `/lib/firmware/brcm/`. The firmware is supplied separately. |
| `rpi4-bluetooth` | Pi 4B metapackage that pulls in the driver, firmware and BlueZ dependencies, installs the board-specific firmware symlink, and enables the `btattach` service on the device. |
| `bluez-alsa` | Provides the BlueZ ALSA A2DP backend and a separate `bluez-alsa-utils` package. |
| `expect` | Provides Expect for automating interactive programs, including Bluetooth pairing. |
| `luci-app-bluetooth` | LuCI interface for adapter control, device management and Bluetooth audio. |

The last three directories are Git submodules. The LuCI app depends on
`bluez-daemon`, `bluez-alsa`, `bluez-alsa-utils` and `expect`.

## Prepare the OpenWrt build

Initialize the submodules from this repository:

```sh
git submodule update --init --recursive
```

Use an OpenWrt build tree configured for the Raspberry Pi 4B
(`bcm27xx`, `bcm2711`). Set up the normal OpenWrt feeds and toolchain first,
including the LuCI feed if building the web interface. Copy the package
directories into the build tree, replacing the example path below:

```sh
OPENWRT=/path/to/openwrt
cp -a kmod-bt-bcm-uart brcm-bt-firmware-4345c0 rpi4-bluetooth \
  bluez-alsa expect luci-app-bluetooth "$OPENWRT/package/"
```

Avoid duplicate package definitions if a feed already provides any of these
packages.

### Firmware and kernel sources

The firmware binary is not included. Place a legally obtained
`BCM4345C0.hcd` in `$OPENWRT/dl/` before building. The package uses
`PKG_HASH:=skip` and its source URL points to a GitHub directory page, so
verify the file's provenance and integrity independently.

The UART package requires `curl` and network access during preparation. It
downloads Bluetooth driver files from the stable Linux repository using
`LINUX_VERSION`, with a per-file fallback to `linux-6.12.y`. A fallback can
mix revisions or produce sources incompatible with the target kernel.
Check the build output and use matching kernel sources if necessary.

## Build

From the OpenWrt build tree:

```sh
cd "$OPENWRT"
make menuconfig
make package/kmod-bt-bcm-uart/compile V=s
make package/brcm-bt-firmware-4345c0/compile V=s
make package/rpi4-bluetooth/compile V=s
```

Select `rpi4-bluetooth` under Network → Bluetooth to include it in the
configuration. For the web interface, also select `luci-app-bluetooth` under
LuCI → Applications. To build it separately, run
`make package/luci-app-bluetooth/compile V=s`. Package outputs are under
`bin/packages/` or `bin/targets/`, depending on the package and build.

## Install and verify

Install `rpi4-bluetooth` and its dependencies using the device's package
manager, or include it in the firmware image. Install the LuCI app separately
if desired. Build the kernel module against the exact kernel used by the
device. The metapackage's installation script enables and starts D-Bus,
Bluetooth and `btattach` on a running device.

The `btattach` init script searches for a `ttyAMA` UART and falls back to
`/dev/ttyAMA1`. It runs `/usr/bin/btattach` with the Broadcom protocol at
3,000,000 baud. Ensure that utility is installed and that the device tree
assigns the correct UART to Bluetooth. If the detected port is wrong, adjust
`rpi4-bluetooth/files/btattach.init` before building.

On the device, check the service and controller:

```sh
/etc/init.d/btattach status
logread | grep -i -E 'bluetooth|hci|brcm|btattach'
bluetoothctl list
```
