This is the documentation of the RSBATechModules Orestes-One VCV Rack module and related Electra-One MIDI controller preset. 

The Orestes-One VCV Rack module provides external VCV Rack parameter control from the Electra-One MIDI controller with two-way display value and control label feedback, remote module switching, automapping etc.  It works together with a custom Electra-One MIDI Controller preset called "VCVRack", which you must have loaded into a preset slot on your Electra-One device.  

Separate user guide pages for the module and the Electra-One preset are linked below, followed by a list of main user workflows using them both together. The main idea is that once you have completed any module mapping you need to do for a Rack patch, you can then let go of your mouse and play the patch using only the Electra-One controller.  

* [Orestes-One module user guide](https://github.com/rjsmith/rsbatech-modules/wiki/Orestes%E2%80%90One-Module-User-Guide)

* [Electra-One VCVRack preset user guide](https://github.com/rjsmith/rsbatech-modules/wiki/Electra-One-VCVRack-Preset-User-Guide)

## Getting Started & Performance

1. Until / unless Orestes-One is added to the VCVRack Library, you will need to install it yourself using a pre-built installer available in this git repository.  You will also need to repeat this process to upgrade the plugin to a later version.


 
## Mapping Workflows

Typical mapping workflows, in approximate order of increasing complexity and sophistication

* Map a small number of performance parameters for one Rack patch only
* Use pre-mapped module mappings from the Orestes-One factory library
* Switch between a Rack patch - level mapping (e.g. some manually mapped Patchmaster modules) and individual module mappings
* Auto-map all modules in a Rack patch that are not already included in the Orestes-One mapping library
* Auto-map a single module
* Manually map a single module (or edit an existing module map), save in the mapping library
* Manage the mapping library loaded into the O1:
  * Import mappings from other O1 mapping library JSON files (or the O1 factory library)
  * Select a different O1 mapping library file
  * Delete all mappings from the current loaded library file for a given plugin
  * Export all mappings from the current loaded library for a given plugin
  * Delete the mapping of a single module from the current loaded library file
etc



