# openwrt-lxc

Bespoke OpenWrt LXC/Incus rootfs image, built with [distrobuilder](https://github.com/lxc/distrobuilder)
from the official OpenWrt release, for use as an `ostype: unmanaged` Proxmox LXC
container.

Forked from [lxc-ci's `images/openwrt.yaml`](https://github.com/lxc/lxc-ci/blob/main/images/openwrt.yaml)
(the source behind the `openwrt` images on images.linuxcontainers.org), with one
addition: `/etc/uci-defaults/99-custom-init` runs once on first boot and, if
present, executes `/mnt/custom-init/init.sh`. Bind-mount a per-deployment init
script (SSH keys, firewall rules, network config, etc.) to that path — the image
itself stays generic and carries no site-specific config or secrets.

## Building

GitHub Actions (`.github/workflows/build.yml`) builds on every push to `main`
and publishes the output as a dated GitHub Release, tagged `latest` as well.
Follows the same `build-dir` + `pack-lxc`/`pack-incus` recipe as
[lxc-ci's `bin/build-distro`](https://github.com/lxc/lxc-ci/blob/main/bin/build-distro),
run directly on the GitHub Actions runner instead of in an Incus build
container.

## Consuming from Proxmox

`pack-lxc` produces the classic LXC image format: `rootfs.tar.xz` +
`meta.tar.xz`. Download `rootfs.tar.xz` from the release into `isos:vztmpl/` on
the Proxmox host and point `ostemplate` at it. See the `openwrt_lxc.yml`
playbook in the `ansible` repo.
