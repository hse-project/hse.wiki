HSE can be installed from release packages in a few simple steps.
Install using the package manager appropriate for your distro, such as
`yum` for RHEL 7 or `dnf` for RHEL 8.  The examples below use `dnf`.

> Install packages from `mpool-kmod`, then `mpool`, and then `hse`.

# mpool-kmod package

Build and install the mpool kernel module from [source](Install-from-Source).

If you update your kernel, you will need to re-build and install the
mpool kernel module.

# mpool packages

Download and install the latest `mpool` and `mpool-devel`
[packages](https://github.com/hse-project/mpool/releases)
for your distro, which contain the user-space API library, CLI, and header
files for the mpool kernel module.
Package names start with `mpool-X.Y.Z` and `mpool-devel-X.Y.Z`, where
`X.Y.Z` is the version.

For example

    $ sudo dnf install -y mpool-X.Y.Z*.rpm
    $ sudo dnf install -y mpool-devel-X.Y.Z*.rpm

# hse packages

Download and install the latest `hse` and `hse-devel`
[packages](https://github.com/hse-project/hse/releases)
for your distro, which contain the HSE library, CLI, and header files.
Package names start with `hse-X.Y.Z` and `hse-devel-X.Y.Z`, where
`X.Y.Z` is the version.

For example

    $ sudo dnf install -y hse-X.Y.Z*.rpm
    $ sudo dnf install -y hse-devel-X.Y.Z*.rpm
