MongoDB&reg; is a popular document-oriented NoSQL database.
The MongoDB implementation is open source, and includes an extensible
framework for integrating different storage engines.

We integrated HSE with MongoDB 3.4.17 to validate its benefits within a
real-world storage application.
The `hse-mongo` [repo](https://github.com/hse-project/hse-mongo) is a fork of
MongoDB that adds support for HSE.
MongoDB with HSE (MongoDB/HSE) demonstrates significantly increased
performance and scalability for many workloads when storing data on SSDs.


# MongoDB Quick Start

The reader is assumed to be familiar with configuring and running MongoDB.
The information provided here is specific to using MongoDB with HSE.

## Install HSE and Create a KVDB

Review the getting started section of this Wiki.  Then, following those
instructions and examples, start by

* Installing HSE and mpool from packages or source
* Configuring an mpool for HSE storage with appropriate permissions
* Creating an HSE KVDB in that mpool to store the MongoDB data

In the `mongod.conf` example below, we assume the name of the mpool
is `mongoData`, which is also the name of the KVDB.


## Library Dependencies

Depending on your distribution and configuration, you may need to
install one or more of `lz4`, `numactl`, `libpcap`.


## Install MongoDB with HSE from Packages

MongoDB/HSE can be installed from release packages.

Download and install the latest `hse-mongo`
[packages](https://github.com/hse-project/hse-mongo/releases) for your distro.
Package names start with `hse-mongodb-*-A.B.C.D-X.Y.Z`, where

* `A.B.C` is the MongoDB version (e.g., `3.4.17`)
* `D` is our MongoDB integration version (e.g., `1`)
* `X.Y.Z` is the minimum HSE release version required (e.g., `1.7.0`)


Install using the package manager appropriate for your distro, such as
`yum` for RHEL 7 or `dnf` for RHEL 8.  For example

    $ sudo dnf install -y hse-mongodb-server-3.4.17.1-1.7.0*.rpm
    $ sudo dnf install -y hse-mongodb-mongos-3.4.17.1-1.7.0*.rpm
    $ sudo dnf install -y hse-mongodb-shell-3.4.17.1-1.7.0*.rpm
    $ sudo dnf install -y hse-mongodb-tools-3.4.17.1-1.7.0*.rpm


## Install MongoDB with HSE from Source

MongoDB/HSE can also be built and installed from source.

### Install Build Prerequisites

Install build prerequisites for your distribution.

RHEL 7.7

    $ sudo subscription-manager repos --enable rhel-7-server-optional-rpms
    $ sudo subscription-manager repos --enable rhel-server-rhscl-7-rpms
    $ sudo yum install -y devtoolset-9 rh-mongodb32-scons.noarch scl-utils
    $ sudo yum install -y libuuid-devel lz4-devel openssl-devel


RHEL 8.1

    $ sudo dnf install -y python2-pip gcc-toolset-9
    $ sudo dnf install -y libuuid-devel lz4-devel openssl-devel
    $ sudo alternatives --set python /usr/bin/python2
    $ pip2 install --user scons

### Compile MongoDB

Clone the latest release tag from the `hse-mongo`
[repo](https://github.com/hse-project/hse-mongo/releases).
Releases are named `rA.B.C.D-hse-X.Y.Z` where

* `A.B.C` is the MongoDB version (e.g., `3.4.17`)
* `D` is our MongoDB integration version (e.g., `1`)
* `X.Y.Z` is the minimum HSE release version required (e.g., `1.7.0`)

For example

    $ git clone https://github.com/hse-project/hse-mongo.git
    $ cd hse-mongo
    $ git checkout r3.4.17.1-hse-1.7.0

Build and install MongoDB/HSE for your distribution as follows.

RHEL 7.7

    $ scl enable rh-mongodb32 bash
    $ scons CC=/opt/rh/devtoolset-9/root/bin/gcc CXX=/opt/rh/devtoolset-9/root/bin/g++ OBJCOPY=/opt/rh/devtoolset-9/root/bin/objcopy -j$(nproc) --ssl --disable-warnings-as-errors --dbg=off --opt=on all

RHEL 8.1

    $ scons CC=/opt/rh/gcc-toolset-9/root/bin/gcc CXX=/opt/rh/gcc-toolset-9/root/bin/g++ OBJCOPY=/opt/rh/gcc-toolset-9/root/bin/objcopy -j$(nproc) --disable-warnings-as-errors --dbg=off --opt=on all

> Do not specify `--ssl` when building for RHEL 8.1.  See the
> [release notes](Release-Notes).

Compiling MongoDB with HSE results in the same set of binaries as are
normally generated when compiling the unmodified source code base.


## New MongoDB Options

MongoDB with HSE adds the following command-line options to
`mongod`, which are reflected in `mongod --help`.

* `--hseMpoolName` is the name of the mpool (KVDB) storing the MongoDB data; default is `mp1`
* `--hseParams` is a string of semi-colon separated HSE parameters; e.g., `"dur_intvl_ms=1000;log_lvl=6"`
* `--hseConfigPath` is the path to an HSE configuration file
* `--hseCollectionCompression` is the compression algorithm applied (`lz4` or `none`); default is `lz4`
* `--hseCollectionCompressionMinBytes` is the min document size (bytes) to compress; default is `0`

These same HSE options are also supported in `mongod.conf`, in addition
to the standard storage configuration options.

    # Standard options
    storage:
      dbPath: /var/lib/mongo
      journal:
        enabled: true
        commitIntervalMs: 100

    # Use Heterogeneous-memory Storage Engine (HSE). This is the default.
    # Specify the mpool (KVDB) for storing data. Default is "mp1".
      engine: hse
      hse:
        mpoolName: mongoData

    # Uncomment to disable or customize compression for HSE.
    # Allowable compression types are "lz4" or "none". Default is "lz4".
    #    collectionCompression: none
    #    collectionCompressionMinBytes: 0

    # Uncomment and edit to use an HSE configuration file.
    #    configPath: <path to HSE config file>

    # HSE parameters for tuning, support, or debug
    #    params:

    # Recommended oplog size for HSE when using replica sets.
    replication:
      oplogSizeMB: 32000
      replSetName: rs1

    # Recommended query and other parameters for HSE
    setParameter:
      internalQueryExecYieldIterations: 100000
      internalQueryExecYieldPeriodMS: 1000
      replWriterThreadCount: 64

Options specified in `hse.params` or `--hseParams` take precedence over those
specified in an HSE configuration file specified via
`hse.configPath` or `--hseConfigPath`.


## Run MongoDB with HSE

Start and manage `mongod` as you would normally.
The owner (UID) and group owner (GID) of the mpool that `mongod` will use
to store data should match the user account running `mongod`.
If `mongod` was installed from RPM packages, you should use the `mongod`
user account.

See the [release notes](Release-Notes) for any limitations or known
issues for a particular release of MongoDB/HSE.



# YCSB Performance Results

Below are results from running YCSB with MongoDB/HSE.
For comparison, we include results from running YCSB with MongoDB 4.2.4
using the default WiredTiger storage engine (MongoDB/WiredTiger).

> MongoDB 4.2.4 was the latest version available at the time we conducted
> this performance study, which is why we selected it for comparison.
> We assume there have been performance improvements made since
> MongoDB 3.4.17, and that integrating HSE with MongoDB 4.2.4 would likely
> produce even better MongoDB/HSE results than those shown below.

Server configuration for each member of a 3-node replica set:

* 2-socket Intel&reg; Xeon&reg; CPU E5-2690 v4
* 256GB DRAM
* 4x Micron&reg; 9300 NVMe SSDs 3.2TB in an LVM striped logical volume
* RHEL 8.1
* MongoDB 3.4.17 with HSE 1.7.0 (MongoDB/HSE)
* MongoDB 4.2.4 with WiredTiger (MongoDB/WiredTiger)

YCSB benchmark configuration:

* 2TB dataset consisting of 2-billion 1,000-byte records
* 96 client threads
* 2 billion operations per workload
* YCSB 0.17.0

For MongoDB/HSE, we specified the HSE configuration file
`/opt/hse/config/mongodb_ycsb.yml` that is installed with HSE.
We also followed all recommended `mongod.conf` settings for HSE from
the example above.

The following table summarizes the YCSB workloads presented here.
The application examples come from the YCSB documentation.

| YCSB Workload | Operations | Application Example |
| :-- | :-- | :-- |
| A | 50% Read; 50% Update | Session store recording user-session activity |
| B | 95% Read; 5% Update | Photo tagging |
| C | 100% Read | User profile cache |
| D | 95% Read; 5% Insert | User status updates |


## Load Phase

YCSB starts by populating the dataset (database) to the size specified.
This is a 100% Insert workload.  Load phase statistics are presented
in the following table.
For this workload, MongoDB/HSE delivered more than 6x the throughput
compared to MongoDB/WiredTiger &mdash; reducing total duration by 84%.

| Load Metric | MongoDB/HSE | MongoDB/WiredTiger |
| :-- | --: | --: |
| Duration (minutes) | 208 | 1,307 |
| Inserts / second | 159,996 | 25,512 |
| Insert 99.9% latency (ms) | 2.7 | 350.7 |



## Run Phase

Run phase throughputs for MongoDB/HSE and MongoDB/WiredTiger are shown in the
following chart.
For these YCSB workloads, MongoDB/HSE delivered up to nearly 8x more
throughput than MongoDB/WiredTiger.

<img src="img/HSE-MongoDB-YCSB-Tput.png?raw=true">

In delivering high throughput, MongoDB/HSE also demonstrated good 99.9% tail
latency, as shown below.
For these YCSB workloads, MongoDB/HSE reduced read tail latency up to 98%,
and write (insert or update) tail latency by as much as 96%.

<img src="img/HSE-MongoDB-YCSB-999.png?raw=true">

Finally, we measured the amount of data written to and read from the drives
on the primary cluster node in the course of executing each workload.
Reducing writes is important for SSDs because it translates to
increased endurance.  Reducing both writes and reads is important for
networked storage to reduce load on the fabric.

The following chart shows the total bytes of data written to or
read from the drives during workload execution.
For these YCSB workloads, MongoDB/HSE reduced bytes read up to 83%, and
bytes written by as much as 71%.

<img src="img/HSE-MongoDB-YCSB-IO.png?raw=true">
