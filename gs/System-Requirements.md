# Hardware Requirements

Hardware requirements are largely dictated by the application embedding HSE,
and the amount of data stored.
The following guidelines are based on experience with previous
application integrations.

* **CPU**: x86_64; 3.0 GHz or higher; 16 threads or more
* **Memory**: 32 GB or more
* **Storage**: SSD volumes *only*; use NVMe for best performance

For systems with multiple direct-attached SSDs, performance can be
**significantly** improved by configuring the SSDs to be balanced
across NUMA nodes.
Tools like [`lstopo`](https://linux.die.net/man/1/lstopo) can
be helpful in creating and verifying a balanced configuration.


# Operating System Requirements

Linux&reg; 64-bit operating system distribution

* Red Hat&reg; Enterprise Linux&reg; 8.1 (RHEL 8.1)
* Red Hat&reg; Enterprise Linux&reg; 7.7 (RHEL 7.7)

HSE, and the mpool component it depends on, may build and run on other
Linux 64-bit distributions, but only those listed above have been tested.


# Library Requirements

Depending on your distribution and configuration, you may need to
install one or more of

* `userspace-rcu`
* `libmicrohttpd`
* `gnutls`
* `nettle`
* `trousers`
* `sos`


# Mpool Requirements

Mpool (object storage media pool) is a loadable kernel module
that implements an object storage device interface on SSD volumes.
HSE stores its data in an mpool, versus a file system or raw volume.
Hence, mpool must be installed and configured on the system as
described in this Wiki.


# Version Requirements

You must install a supported combination of HSE and mpool
releases from the `hse`, `mpool`, and `mpool-kmod` repos.
The table below specifies the supported combinations, referred
to as HSE *stacks*.

| HSE Stack | hse version | mpool version | mpool-kmod version |
| :-- | --: | --: | --: |
| s0 | r1.7.0 | r1.7.0 | r1.7.0 |

To further simplify deployment, we are collaborating with the Linux community
to get HSE and mpool into popular distributions.
