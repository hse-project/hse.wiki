HSE can be installed from release packages in a few simple steps.
Install using the package manager appropriate for your distro, such as
`yum` for RHEL 7 or `dnf` for RHEL 8.  The examples below use `dnf`.

> Install packages from `mpool-kmod`, then `mpool`, and then `hse`.

# mpool-kmod package

Download and install the latest `mpool-kmod`
[package](https://github.com/hse-project/mpool-kmod/releases)
for your distro and kernel, which contains the mpool kernel module.
Package names start with `mpool-kmod-X.Y.Z`, where `X.Y.Z` is the version.

For example

    $ sudo dnf install -y mpool-kmod-1.7.0*.rpm

Validate that the kernel module loaded correctly by confirming that `mpool`
appears in the output of the `lsmod` command.  If it does not appear,
try manually loading the kernel module using `sudo modprobe mpool`.

If you update your kernel, you will need to install the corresponding
version of the `mpool-kmod` package.

# mpool packages

Download and install the latest `mpool` and `mpool-devel`
[packages](https://github.com/hse-project/mpool/releases)
for your distro, which contain the user-space API library, CLI, and header
files for the mpool kernel module.
Package names start with `mpool-X.Y.Z` and `mpool-devel-X.Y.Z`, where
`X.Y.Z` is the version.

For example

    $ sudo dnf install -y mpool-1.7.0*.rpm
    $ sudo dnf install -y mpool-devel-1.7.0*.rpm

# hse packages

Download and install the latest `hse` and `hse-devel`
[packages](https://github.com/hse-project/hse/releases)
for your distro, which contain the HSE library, CLI, and header files.
Package names start with `hse-X.Y.Z` and `hse-devel-X.Y.Z`, where
`X.Y.Z` is the version.

For example

    $ sudo dnf install -y hse-1.7.0*.rpm
    $ sudo dnf install -y hse-devel-1.7.0*.rpm
