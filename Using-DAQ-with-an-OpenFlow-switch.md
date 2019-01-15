In this tutorial you will connect a physical network switch supporting the OpenFlow protocol to DAQ and run some tests.
This configuration is also referred to as [Test Lab Setup](https://github.com/faucetsdn/daq/blob/master/docs/test_lab.md)

You will also put DAQ in "no_test" or "network" mode so that the devices can be accessed for troubleshooting or configuration purposes.

## Physical network switch

This tutorial can be done with any physical network switch that supports OpenFlow.
The Faucet SDN projects has an up-to-date [list of tested physical switches](https://github.com/LUSHDigital/LushRooms/blob/master/images/lrpi_01.jpg) from different vendors that can be useful to select a suitable product.

However, in this tutorial we will be using the [Zodiac FX](https://northboundnetworks.com/products/zodiac-fx).

<img alt="Zodiac FX" src="https://user-images.githubusercontent.com/1533891/51191060-7fa5fd80-18db-11e9-85ae-bbcc6b123468.png" width="80%" height="80%">

This is an inexpensive compact network switch that supports OpenFlow and that is designed for desk based operation and for learning.

## Port layout and physical connections to the Zodiac FX

The zodiac FX network switch has only 4 ports.
In the default configuration, the first 3 ports are connected to the data plane and the 4th one is connected to the control plane.

To use DAQ with the Zodiac FX or any other OpenFlow physical network switch, you need to connect the computer running DAQ to the control plane port and to one of the data plane ports.

For this tutorial, use one ethernet port on the DAQ computer to connect to port 4 (control plane) and one to port 3 (data plane). Take note of which ethernet adapter names are used, as these will need to be inputted into the dAQ configuration file.

Also connect a USB to micro-USB cable between the DAQ computer and the Zodiac FX.

For further information, refer to the [test lab](https://github.com/faucetsdn/daq/blob/master/docs/test_lab.md) documentation page.

## Configuration of the Zodiac FX

The following steps are device specific and based on the Zodiac FX. 
Consult your device manual if your physical switch is different for similar configuration options.

To configure the Zodiac FX, we will be using the screen command, pointing it to the correct USB device.

First, let's find the name of the Zodiac FX USB interface:

```
ls /dev/tty*
```

This will show all of the USB serial connections, including the Zodiac FX one, that is likely to be similar tp `/dev/ttyACM0`.

## Configuration of DAQ to enable the physical switch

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
