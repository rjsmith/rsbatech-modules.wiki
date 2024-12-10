This is the documentation of the RSBATechModules Orestes-One VCV Rack module and related Electra-One Mk II MIDI controller preset. 

The Orestes-One VCV Rack module provides external VCV Rack parameter control from the Electra-One MK II MIDI controller with two-way display value and control label feedback, remote module switching, automapping etc.  It works together with a custom Electra-One MIDI Controller preset called "VCV Rack 2", which you must have loaded into a preset slot on your Electra-One device. 

[First demo and basic mapping tutorial (Youtube)](https://www.youtube.com/watch?v=rX2rZA0CANs "VCVRack patch control with Electra One MIDI Controller | First Demo")

Separate user guide pages for the module and the Electra-One preset are linked below, followed by a list of main user workflows using them both together. The main idea is that once you have completed any module mapping you need to do for a Rack patch, you can then let go of your mouse and play the patch using only the Electra-One controller.  

* [Orestes-One module user guide](https://github.com/rjsmith/rsbatech-modules/wiki/Orestes%E2%80%90One-Module-User-Guide)

* [Electra-One VCVRack preset user guide](https://github.com/rjsmith/rsbatech-modules/wiki/Electra-One-VCVRack-Preset-User-Guide)

> [!WARNING]
> *10 Dec 2024+* The "VCV Rack 2" Electra One MK II preset will ONLY work with firmware 4.0 or above.
> *10 Dec 2024+* Please install the [latest 4.0.0 beta firmware](https://forum.electra.one/t/v4-0-testing-was-v3-7/3219) before trying to run this preset. 

## Getting Started

1. Until / unless the RSBATechModules VCVRack plugin is added to the VCVRack Library, you will need to install it yourself using a [pre-built installer](https://github.com/rjsmith/rsbatech-modules/releases) available in this git repository.  See the repo README for instructions on how to [install the pre-built binaries](https://github.com/rjsmith/rsbatech-modules?tab=readme-ov-file#installation-from-repo---built-installers) or [compile and install](https://github.com/rjsmith/rsbatech-modules?tab=readme-ov-file#building--installation-from-source-code) yourself.

2. Make sure you running Electra One MK II firmware v4.0.0 (current beta) or above.

3. (**Needed until the Electra-One MK II firmware 4.0 is available and the [app.electra](https://app.electra.one/electra) "Controller" page provides direct access to this setting**) Paste this into the Development Sandbox browser page to disable Electra One's automated "reset to default" action when you double tap a pot (it interferes with the reset value command sent to the Orestes One module by the VCV Rack preset, making it almost unusable):

```
{
  "uiFeatures": {
    "controlDoubleClickAction": "none"
  }
}
```
This preset also uses the new [v4.0 Preset Menu feature](https://forum.electra.one/t/v4-0-testing-was-v3-7/3219/72), so it is recommended to also configure a custom hardware button layout that includes the ```openPresetMenu``` action (you can also access the same preset actions using multi-pot touches).  eg:

```
{
  "version": 2,
   "uiFeatures": {
    "controlDoubleClickAction": "none"
  },
  "hardware": {
    "useDefaultLayout": false,
    "usePotTouchShortcuts": true,
    "buttons": {
      "leftTop": {
        "primary": "switchControlSetPrev"
      },
      "leftMiddle": {
        "primary": "switchControlSetNext"
      },
      "leftBottom": {
        "primary": "openPresetMenu"
      },
      "rightTop": {
        "primary": "togglePerformancePage"
      },
      "rightMiddle": {
        "primary": "openPresetsMenu"
      },
      "rightBottom": {
        "primary": "openPagesMenu"
      }
    }
  }
}
``` 

4. Load the ["VCV Rack 2" preset](https://app.electra.one/preset/4rIzUF8a60kXiYsyvlTN) from the Electra-One Preset Library into a free preset slot on your Electra One controller.  Make sure your Electra-One is connected to your computer via USB.

5. Add the Orestes-One module to a VCVRack patch.  It will automatically load a copy of the [factory module mapping library](https://github.com/rjsmith/rsbatech-modules/wiki/Factory-Module-Mapping-Library) (the mapped module count in the bottom right-hand corner should be greater than zero!)

6. Select the four MIDI Ports needed for 2-way communication with your Electra-One controller (the Electra-One USB port names might be different on your computer - they vary between mac, windows and linux):
   - e1 data port input = Electra Port 1 Channel 1
   - e1 data port output = Electra Port 1 Channel 1
   - e1 ctrl port input = Electra CTRL Channel 1
   - e1 ctrl port input = Electra CTRL Channel 1

7. Orestes-One will load and copy its [factory mapping library](https://github.com/rjsmith/rsbatech-modules/wiki/Orestes%E2%80%90One-Module-User-Guide#factory-mapping-library) into the module if the preset does not already have a mapping library selected.  The number label on the bottom right-hand corner shows the number of loaded mapped modules. 

8. The Electra-One "VCV Rack 2" preset should briefly show "Searching for compatible Orestes-One..." on Page 1, then display the current parameter mappings in the Orestes-One module. If there are none, this will just show a page with unmapped controllers.

9. Press pots 7,8 & 9 together (or press the Electra-One  **[MENU]** button and select Page 12 "Select Module").

10. Page 12 "SELECT Module" will display any pre-mapped modules in your VCVRack patch that is in the loaded mapping library.  Press a module  button control on the Electra-One display to load that mapping into Orestes-One. 

11. Electra-One switches to Page 1. You can now start adjusting any of the first 36 controls which will immediately change the mapped VCVrack module parameter.

See [Pages 1-6](https://github.com/rjsmith/rsbatech-modules/wiki/Electra-One-VCVRack-Preset-User-Guide#pages-1---6) for more details on how to use and navigate around the VCVRack patch. 
 
## Mapping Workflows

Typical mapping workflows, in approximate order of increasing complexity and sophistication

* Map a small number of performance parameters for one Rack patch only
* Use pre-mapped module mappings from the Orestes-One factory library
* Switch between a [Rack patch - level mapping](https://github.com/rjsmith/rsbatech-modules/wiki/Orestes%E2%80%90One-Module-User-Guide#rack---level-mapping) (e.g. some manually mapped Patchmaster modules) and individual module mappings
* Auto-map all modules in a Rack patch that are not already included in the Orestes-One mapping library
* Auto-map a single module
* Manually map a single module (or edit an existing module map), save in the mapping library (**this is the recommended approach to map and save modules to your mapping library**)
* Manage the mapping library loaded into the O1:
  * Import /overwrite mappings from another O1 mapping library JSON file
  * Import / overwrite mappings using the RSBATechModules factory mapping library
  * Select a different O1 mapping library file
  * Delete all mappings from the current loaded library file for a given plugin
  * Export all mappings from the current loaded library for a given plugin
  * Delete the mapping of a single module from the current loaded library file




