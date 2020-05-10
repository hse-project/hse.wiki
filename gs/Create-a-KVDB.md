After [configuring an mpool](Configure-Storage) for HSE storage, you
can create (store) a KVDB in the mpool using the `hse` CLI.

Continuing with the prior [example](Configure-Storage#configuration-example),
we create a KVDB in the mpool `mydb`.

    $ hse kvdb create mydb
    $ hse kvdb list
    kvdbs:
    - name: mydb
      label: raw

The name and label of the KVDB are simply the name and label of the mpool
that stores it.  In a later example, we will update the label to
something more descriptive.

At this point, the KVDB is ready to use with one of the applications that
has already been integrated with HSE, or with your own application.

The remainder of this section defines HSE configuration parameters,
and provides further `hse` CLI usage examples.
For the applications integrated with HSE that are described in this Wiki,
detailed configuration information is provided with their individual
documentation.


# Configuration Parameters

HSE configuration parameters can be specified in several ways.

* Directly in `hse` CLI commands as `<param>=<value>` pairs
* From a configuration file passed to the `hse` CLI with the `-c` option
* In HSE API calls using functions for specifying parameters directly
or reading them from a configuration file

HSE parameters apply to either a KVDB, or to a key-value store (KVS) within
a KVDB.  A KVS in a KVDB is analogous to a table in a relational
database.  These and other [HSE concepts](Concepts) are described in
the section on developing HSE applications.

When using the `hse` CLI, only persistent parameters need to be specified.
Specifying non-persistent parameters has no effect.

> The configuration parameters listed below are part of the stable HSE API.
> Configuration files installed for applications that have been
> integrated with HSE may use experimental parameters.


## KVDB Parameters

| Parameter | Description | Default | Persistent |
| :-- | :-- | --: | --: |
| `dur_intvl_ms` | Max time data is cached before flushing to media (ms) | 500 | No |
| `log_lvl` | Syslog severity level (0=emergency; 7=debug) | 7 | No |
| `read_only` | Read-only mode enabled (0=disabled; 1=enabled) | 0 | No |


## KVS Parameters

| Parameter | Description | Default | Persistent |
| :-- | :-- | --: | --: |
| `pfx_len` | Key prefix length (bytes) | 0 | Yes |


The KVS `pfx_len` parameter directly supports the
HSE [data model](Concepts#data-model), and its proper setting is fundamental
to achieving maximum performance from HSE.


# Configuration Files

The parameters for a KVDB, and any KVS within that KVDB, can be specified
in a configuration file using [YAML](https://yaml.org) format.
They syntax is mostly easily defined by example.

    apiVersion: 1
    kvdb:
        dur_intvl_ms: 200
        log_lvl: 6
    kvs:
        pfx_len: 8
    kvs.kvs1:
        pfx_len: 0
        
This file specifies a `dur_intvl_ms` of 200ms and `log_lvl` of 6 for the KVDB.
Every KVS created in the KVDB will have a `pfx_len` of 8 bytes, except
for the KVS named `kvs1`, which will have a `pfx_len` of 0 bytes.

Unspecified parameters get their default values.  Values for parameters which
are persistent, and which have already been applied, are ignored.
The only required key is `apiVersion` specifying the schema, which
is currently 1.

When a configuration file is passed to the `hse` CLI, any parameters
specified directly on the command line will override those in the
configuration file.


# Configuration Examples

HSE requires minimal configuration beyond configuring mpool storage
and creating a KVDB.

## Managing KVS

Most often a client application will use the HSE API to create
the one or more KVS it needs for storing collections of key-value data
in accordance with the HSE [data model](Concepts#data-model).
However, KVS can also be managed from the `hse` CLI.

Continuing with our example KVDB, we create two KVS.

    $ hse kvs create mydb/docData docData.pfx_len=0
    $ hse kvs create mydb/docIdx docIdx.pfx_len=16
    $ hse kvs create mydb/docIdxAlt docIdxAlt.pfx_len=12

    $ hse kvdb list -v
    kvdbs:
    - name: mydb
      label: raw
      kvslist:
        - mydb/docData
        - mydb/docIdx
        - mydb/docIdxAlt

Similarly, we can remove a KVS from the KVDB, along with any
key-value data it stores.

    $ hse kvs destroy mydb/docIdxAlt
    $ hse kvdb list -v
    kvdbs:
    - name: mydb
      label: raw
      kvslist:
        - mydb/docData
        - mydb/docIdx

## Managing KVDB

As previously noted, the name and label of a KVDB are simply the name
and label of the mpool that stores it.  Hence, the `mpool` CLI is
used to change the name or label of a KVDB.  Note that an mpool (and
hence KVDB) must be deactivated to rename it.

    $ sudo mpool deactivate mydb
    $ sudo mpool rename mydb docDB
    $ sudo mpool activate docDB
    $ sudo mpool set docDB label=Weather_Docs

    $ hse kvdb list -v
    kvdbs:
    - name: docDB
      label: Weather_Docs
      kvslist:
        - docDB/docData
        - docDB/docIdx

HSE implements the physical removal of logically deleted data
as a background operation.  Physical removal can also be forced
from the `hse` CLI.  This operation can take up to several
minutes depending on the amount of data stored in the KVDB, among
other factors, and so a timeout can be specified.

    $ hse kvdb compact --compact --timeout 120 docDB


Finally, a KVDB is deleted by destroying the mpool that stores it.

    $ sudo mpool destroy docDB
    $ hse kvdb list
    No KVDBs found
