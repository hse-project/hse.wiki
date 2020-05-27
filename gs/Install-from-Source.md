HSE can be built and installed from source in a few simple steps.
When installing the packages built, use the package manager appropriate for
your distro, such as `yum` for RHEL 7 or `dnf` for RHEL 8.
The examples below use `dnf`.

> Build and install from `mpool-kmod`, then `mpool`, and then `hse`.

# Prerequisites

To build HSE and mpool, you must first install all required prerequisites
as specified in the [release notes](Release-Notes).


# mpool-kmod repo

Clone the latest release tag from the `mpool-kmod`
[repo](https://github.com/hse-project/mpool-kmod/releases),
which contains the mpool kernel module source.
Releases are named `rX.Y.Z`, where `X.Y.Z` is the version.

For example

    $ git clone https://github.com/hse-project/mpool-kmod.git
    $ cd mpool-kmod
    $ git checkout rX.Y.Z

Build and install as follows, with paths adjusted for your platform
and release:

    $ make package
    $ sudo dnf install -y builds/release/kmod-mpool-<kernel release>-X.Y.Z*.rpm

Validate that the kernel module loaded correctly by confirming that `mpool`
appears in the output of the `lsmod` command.  If it does not appear,
try manually loading the kernel module using `sudo modprobe mpool`.

If you update your kernel, you will need to re-build and install the
mpool kernel module.


# mpool repo

Clone the latest release tag from the `mpool`
[repo](https://github.com/hse-project/mpool/releases),
which contains the mpool user-space API and CLI source.
Releases are named `rX.Y.Z`, where `X.Y.Z` is the version.

For example

    $ git clone https://github.com/hse-project/mpool.git
    $ cd mpool
    $ git checkout rX.Y.Z

Build and install as follows, with paths adjusted for your platform
and release:

    $ make package
    $ sudo dnf install -y builds/release*/mpool-X.Y.Z*.rpm
    $ sudo dnf install -y builds/release*/mpool-devel-X.Y.Z*.rpm


# hse repo

Clone the latest release tag from the `hse`
[repo](https://github.com/hse-project/hse/releases),
which contains the HSE source.
Releases are named `rX.Y.Z`, where `X.Y.Z` is the version.

For example

    $ git clone https://github.com/hse-project/hse.git
    $ cd hse
    $ git checkout rX.Y.Z

Build and install as follows (with paths adjusted for your release):

    $ make package
    $ sudo dnf install -y builds/release/hse-X.Y.Z*.rpm
    $ sudo dnf install -y builds/release/hse-devel-X.Y.Z*.rpm
