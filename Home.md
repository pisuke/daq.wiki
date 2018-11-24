# Welcome to the DAQ documentation wiki!

DAQ (Device Automated Qualification) is a framework based on the [Software Defined Networking (SDN)](https://en.wikipedia.org/wiki/Software-defined_networking) approach and it uses the [Faucet SDN controller](https://faucet.nz/) to automate network configuration and Internet of Things (IoT) device testing. 

At the basis of the DAQ framework there is the idea to apply security principles to IP-based devices installed in the built environment throughout their lifecycle: before, during, and after construction.

To do this, DAQ offers many functionalities:

* Testing of enterprise IoT devices for compliance to established network and security standards.
* Dynamic management of network infrastructure to appropriately restrict communication patterns.
* Pushing IoT specifications to device developers using test-driven development methodologies.

## Tutorials
TODO

### Pre-requisites and software dependencies

To get started with DAQ and to do the tutorials you need to have a computer with at least 2GB or RAM and 10GB of free disk storage.

DAQ has many dependencies, but it simplifies the installation to the end user by providing a script that automates the installation its software dependencies.

The most important dependencies are the [Faucet SDN controller](https://faucet.nz/) and [Open vSwitch](https://www.openvswitch.org/). 
Because Open vSwitch is based on the Linux kernel, DAQ only runs on Linux distributions.


### List of tutorials
* [[Getting started]]
* [[MUD files and ACLs]]
* [[Device specifications and groups]]
* [[BACnet communication testing]]

## Reference documentation

### Introduction
* [DAQ Readme](https://github.com/faucetsdn/daq)
* [Building DAQ](https://github.com/faucetsdn/daq/blob/master/docs/build.md)

### Configuration
* [Configuration options](https://github.com/faucetsdn/daq/blob/master/docs/options.md)
* [Firebase dashboard installation instructions](https://github.com/faucetsdn/daq/blob/master/docs/firebase.md)
* [Network topologies](https://github.com/faucetsdn/daq/blob/master/docs/topologies.md)
* [Test lab setup](https://github.com/faucetsdn/daq/blob/master/docs/test_lab.md)
* [MUD files ACL generator](https://github.com/faucetsdn/daq/blob/master/docs/mudacl.md)
* [Device configuration](https://github.com/faucetsdn/daq/blob/master/docs/device_specs.md)
* [Schema validator setup](https://github.com/faucetsdn/daq/blob/master/docs/validator.md)

### Usage examples

* [DAQ run log](https://github.com/faucetsdn/daq/blob/master/docs/run_log.md)
* [Packet capture of DAQ startup sequence](https://github.com/faucetsdn/daq/blob/master/docs/startup_pcap.md)

### Testing

* [Testing BACnet](https://github.com/faucetsdn/daq/blob/master/docs/testing_bacnet.md)
* [Adding a runtime test](https://github.com/faucetsdn/daq/blob/master/docs/add_test.md)

## Questions?

Join the [daq-users@googlegroups.com](https://groups.google.com/forum/#!forum/daq-users) mailing
list to post a question and participate in the discussions about using DAQ for device testing.

If you would like to report a bug or problem with using DAQ, please [file and issue](https://github.com/faucetsdn/daq/issues), including information about the context of your problem. 

## Further readings

* [DAQ change log](https://github.com/faucetsdn/daq/blob/master/docs/changelog.md)
* [Taming the IoT: Operationalized Testing to Secure Connected Devices](https://www.computer.org/csdl/mags/co/2018/06/mco2018060090-abs.html)
