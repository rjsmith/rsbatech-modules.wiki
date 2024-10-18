This is the documentation of the RSBATechModules Pylades VCV Rack module and related TouchOSC controller preset.

The Pylades VCV Rack module provides external VCV Rack parameter control from TouchOSC with two-way display value and control label feedback, remote module switching, automapping etc. It works together with a custom TouchOSC preset called "Pylades", which you must have loaded and connected within TouchOSC running on your controller device.

Separate user guide pages for the module and the TouchOSC preset are linked below, followed by a list of main user workflows using them both together. The main idea is that once you have completed any module mapping you need to do for a Rack patch, you can then let go of your mouse and play the patch using only the TouchOSC preset.

1. Until / unless Pylades is added to the VCVRack Library, you will need to install it yourself using a [pre-built installer](https://github.com/rjsmith/rsbatech-modules/releases) available in this git repository.  See the repo README for instructions on how to [install the pre-built binaries](https://github.com/rjsmith/rsbatech-modules?tab=readme-ov-file#installation-from-repo---built-installers) or [compile and install](https://github.com/rjsmith/rsbatech-modules?tab=readme-ov-file#building--installation-from-source-code) yourself.

2. (Until the VCV Rack 2 preset is available on PatchStorage) Download and open the latest VCV Rack 2 TouchOSC preset in [this repository touchosc folder](https://github.com/rjsmith/rsbatech-modules/tree/main/touchosc).

3. Add the Pylades module to a VCVRack patch (from the RSBATechModules plugin).

4. Open the TouchOSC Connections window "OSC" tab, set up a new UDP connection with:
4.1 Host = IP address of the machine running VCVRack on your network
4.2 Send Port = a free port on the machine running VCVRack on your network
4.3 Receive Port = a free port on your TouchOSC device
4.4 Zeroconf = "Default"

![TouchOSC Controller](https://github.com/rjsmith/rsbatech-modules/blob/main/images/TouchOSCConnections.png?raw=true "Pylades TouchOSC connections")  | 




