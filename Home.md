# HSE: Heterogeneous-Memory Storage Engine

**HSE** is an embeddable
key-value store designed for SSDs based on NAND flash or persistent memory.
HSE optimizes performance and endurance by orchestrating data
placement across DRAM and multiple classes of SSDs or other
solid-state storage.

HSE is ideal for powering NoSQL, Software-Defined Storage (SDS),
High-Performance Computing (HPC), Big Data,
Internet of Things (IoT), and Artificial Intelligence (AI) solutions.

## Key Features

* Standard and advanced key-value operators
* Full transactions with snapshot-isolation spanning multiple
independent key-value collections
* Cursors for iterating over snapshot views
* Data model for optimizing mixed use-case workloads in a single data store
* Key and value compression
* Flexible durability controls
* Configurable data orchestration schemes
* C API library that can be embedded in any application

## Benefits

* Scales to terabytes of data and hundreds of billions of keys per store
* Efficiently handles thousands of concurrent operations
* Dramatically improves throughput, latency, write-amplification,
and read-amplification versus common alternatives for many workloads
* Optionally combines multiple classes of solid-state storage to
optimize performance and endurance

# Getting Started

This Wiki contains all the information you need to install HSE, run
applications that have already been integrated with HSE, or integrate your
own applications.
See the sidebar index for next steps.
