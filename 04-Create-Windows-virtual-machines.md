# Automatically create Windows guests

`quickget` can download [**Windows 10**](https://www.microsoft.com/software-download/windows10) and [**Windows 11**](https://www.microsoft.com/software-download/windows11) automatically and create an optimised virtual machine configuration.
This configuration also includes the [VirtIO drivers for Windows](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/).

`quickget` can also download Windows Server [2016](https://www.microsoft.com/en-us/evalcenter/download-windows-server-2016), [2019](https://www.microsoft.com/en-us/evalcenter/download-windows-server-2019), and [2022](https://www.microsoft.com/en-us/evalcenter/download-windows-server-2022).

**NOTE!** Windows Server does not have automated installation and does not automatically configure VirtIO as it uses emulated IDE disks and Intel E1000 network devices instead.

``` shell
quickget windows 11
quickemu --vm windows-11.conf
```

-   Complete the installation as you normally would.
-   All relevant drivers and services should be installed automatically.
-   A local administrator user account is automatically created, with
    these credentials:
    -   Username: `Quickemu`
    -   Password: `quickemu`

**Regional versions**

By default `quickget` will download the *"English International"* release (*"English (United States)"* for server releases), but you can
optionally specify one of the supported languages: For example:

``` shell
quickget windows 11 "Chinese (Traditional)"
```

The default Windows 11 configuration looks like this:

``` shell
guest_os="windows"
disk_img="windows-11/disk.qcow2"
iso="windows-11/windows-11.iso"
fixed_iso="windows-11/virtio-win.iso"
tpm="on"
secureboot="off"
```

-   `guest_os="windows"` instructs `quickemu` to optimise for Windows.
-   `fixed_iso=` specifies the ISO image that provides VirtIO drivers.
-   `tpm="on"` instructs `quickemu` to create a software emulated TPM device using `swtpm`.

# Windows 11 System Requirements

Windows 11 has stricter hardware requirements than previous versions. Microsoft requires:

- **Minimum 2 CPU cores** (1 GHz or faster)
- 4 GB RAM minimum
- TPM 2.0
- Secure Boot capable

## CPU Core Requirement

As of quickemu 4.9.7, Windows 11 guests automatically receive a minimum of 2 CPU cores, even on hosts with limited resources. This prevents installation failures that occur when Windows 11 detects fewer than 2 cores.

You can still allocate more cores by setting `cpu_cores` in your configuration file:

```shell
cpu_cores="4"
```

See [PR #1797](https://github.com/quickemu-project/quickemu/pull/1797) for implementation details.

# Known Issues

## SPICE display causes freezes

Windows 10 and Windows 11 guests may freeze approximately 20 seconds after boot when using `--display spice`. The freeze typically occurs when interacting with the VM, such as opening files or a web browser.

**Workaround**: Use the default SDL display instead of SPICE:

```shell
# Instead of this (causes freezes):
quickemu --vm windows-11.conf --display spice

# Use this:
quickemu --vm windows-11.conf
```

**Trade-off**: Window resizing and SPICE-specific features (clipboard sharing, USB redirection via SPICE) will not be available with SDL display.

This appears to be an upstream SPICE/QEMU limitation rather than a quickemu bug. See [issue #1670](https://github.com/quickemu-project/quickemu/issues/1670) for details.