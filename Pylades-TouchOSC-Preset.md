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

When the TouchOSC preset is first opened, it will start sending a OSC command every few seconds looking for an Pylades VCVRack module to receive and respond with its plugin version. You will see a "Searching for compatible Pylades" message.

If versions match, the warning disappears, and Pages 1-6 will show the current loaded mapped parameters in the Pylades plugin (if any).

If versions do not match, the warning turns red and shows "Incompatible Pylades module". See the [Pylades Getting Started guide](https://github.com/rjsmith/rsbatech-modules/wiki/Pylades#getting-started) for more details.

## Control Pages 1 - 6

The Pylades TouchOSC preset offers six pages of 36 faders, which means you can map up to 216 separate parameters for a single VCVRack module, or 216 Rack - wide parameters.

Each control has a horizontal fader, a LCD showing the mapped parameter name (as reported by the mapped module itself - you don't need to set that up yourself) and the current parameter value, again as reported by the mapped module itself. 

The fader uses TouchOSC's [RELATIVE response mode](https://hexler.net/touchosc/manual/controls#fader), which means when you place your finger anywhere within the fader, the fader will not immediately jump to a new value. You can then drag your finger left and right to adjust the fader's value.


