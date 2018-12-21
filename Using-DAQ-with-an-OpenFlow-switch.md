In this tutorial you will connect a physical network switch supporting the OpenFlow protocol to DAQ and run some tests.
This configuration is also referred to as [Test Lab Setup](https://github.com/faucetsdn/daq/blob/master/docs/test_lab.md)

You will also put DAQ in "no_test" or "network" mode so that the devices can be accessed for troubleshooting or configuration purposes.

## Physical network switch

[Zodiac FX](https://northboundnetworks.com/products/zodiac-fx)

`misc/system_phy.conf`

* `ext_dpid`: Data plane ID for the connected physical switch.
* `ext_ctrl`: Interface name of the control-plane network.
* `ext_intf`: Interface name of the data-plane network.
* `ext_ofpt`: Controller OpenFlow port (defaults to 6653).
* `ext_ofip`: Controller control plane IP address (and subnet).
* `ext_addr`: External switch IP address (used to verify the connection).
* `sec_port`: Port of secondary (external) switch for the data-plane uplink (defaults to 7, but needs to be 3 for Zodiac FX).

TODO

## No test mode

`cmd/run -n`

`cmd/run -k`

TODO

Go to the next tutorial > [[MUD files and ACLs]]
