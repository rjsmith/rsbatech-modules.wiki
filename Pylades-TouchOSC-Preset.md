User guide for the "Pylades" TouchOSC VCVRack preset. This is designed to work with the VCVRack [Pylades module](https://github.com/rjsmith/rsbatech-modules/wiki/Pylades).

## Getting Connected

The TouchOSC preset needs a 2-way OSC network connection to a Pylades VCVRack module.   

```
Pylades VCVRack  +-------------------------> [Address & Port]
[Address & Port] <-------------------------+ TouchOSC
```

On TouchOSC, use its Connection tab to set up an OSC UDP connection with:

* **Host** = the IP address of the computer running VCVRack (try using the Browse button)
* **Sender Port** = the port configured as the Pylades VCVRack module OSC Receiver port.
* **Receiver Port** = a port on the TouchOSC device (try something in the range 8880 - 8889).

For further help, see the [Getting started - OSC guide](https://hexler.net/touchosc/manual/getting-started-osc) on the TouchOSC website.

