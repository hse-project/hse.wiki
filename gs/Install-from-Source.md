HSE can be built and installed from source in a few simple steps.

# Prerequisites

To build HSE and mpool, you may need to install several prerequisites.
Common prerequisites include

    $ sudo dnf groupinstall "Development Tools"
    $ sudo dnf install cmake gcc-c++ rpm-build
    $ sudo dnf install elfutils-libelf-devel
    $ sudo dnf install libuuid-devel openssl-devel


# mpool-kmod repo

Clone the latest release tag from the `mpool-kmod`
[repo](https://github.com/hse-project/mpool-kmod/releases),
which contains the mpool kernel module source.
Releases are named `rX.Y.Z` (e.g., `r1.7.0`).

Build and install as follows (with paths adjusted for your platform):

    $ cd mpool-kmod
    $ make package
    $ sudo dnf install -y builds/release.el8/mpool-kmod-master-*.rpm

If you update your kernel, you will need to re-build and install the
mpool kernel module.


# mpool repo

Clone the latest release tag from the `mpool`
[repo](https://github.com/hse-project/mpool/releases),
which contains the mpool user-space API and CLI source.
Releases are named `rX.Y.Z` (e.g., `r1.7.0`).

Build and install as follows (with paths adjusted for your platform):

    $ cd mpool
    $ make package
    $ sudo dnf install -y builds/release.el8/mpool-master-*.rpm
    $ sudo dnf install -y builds/release.el8/mpool-devel-master-*.rpm


# hse repo

Clone the latest release tag from the `hse`
[repo](https://github.com/hse-project/hse/releases),
which contain the HSE source.
Releases are named `rX.Y.Z` (e.g., `r1.7.0`).

Build and install as follows:

    $ cd hse
    $ make package
    $ sudo dnf install -y builds/release/hse-master-*.rpm
    $ sudo dnf install -y builds/release/hse-devel-master-*.rpm

