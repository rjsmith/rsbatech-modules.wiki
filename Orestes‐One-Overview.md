This is the documentation of the RSBATechModules Orestes-One VCV Rack module and related Electra-One Mk II or Electra-One Mini MIDI controller presets. 

The Orestes-One VCV Rack module provides external VCV Rack parameter control from the Electra-One MK II or Electra-One Mini MIDI controller with two-way display value and control label feedback, remote module switching, automapping etc.  It works together with a custom Electra-One MIDI Controller preset called "VCV Rack 2", which you must have loaded into a preset slot on your Electra-One device. 

[First demo and basic mapping tutorial (Youtube)](https://www.youtube.com/watch?v=rX2rZA0CANs "VCVRack patch control with Electra One MK II MIDI Controller | First Demo")

Separate user guide pages for the module and the Electra-One preset are linked below, followed by a list of main user workflows using them both together. The main idea is that once you have completed any module mapping you need to do for a Rack patch, you can then let go of your mouse and play the patch using only the Electra-One controller.  

* [Orestes-One module user guide](https://github.com/rjsmith/rsbatech-modules/wiki/Orestes%E2%80%90One-Module-User-Guide)

* [Electra-One Mk II preset user guide](https://github.com/rjsmith/rsbatech-modules/wiki/Electra-One-Mk-II-VCVRack-Preset-User-Guide)

* [Electra-One Mini preset user guide](https://github.com/rjsmith/rsbatech-modules/wiki/Electra-One-Mini-VCVRack-Preset-User-Guide)

> [!WARNING]
> **10 May 2025** The "VCV Rack 2" presets will ONLY work with firmware **4.0** or above running on an **Electra One MK II** or an **Electra One Mini** (sorry MK I owners, see [this post](https://community.vcvrack.com/t/beta-rsbatechmodules-plugin-module-remote-control-with-touchosc-or-the-electra-one-midi-controller/23599/4) on the VCVRack forum).

## Getting Started

1. Install the Orestes-One module from the [VCVRack library](https://library.vcvrack.com/RSBATechModules/OrestesOne)

2. Make sure you running Electra One MK II or Electra One Mini firmware **v4.0.0** or above.

3. To improve your experience of using the VCVRack preset on Electra One, I recommend to change these device configuration settings (either from the [https://app.electra.one/electra/](app.electra.one/electra/) Configuration tab, or on the device itself ([https://docs.electra.one/userguide/settings.html]("Settings" page)):

    - "User Interface" -> Control tap actions -> Double-tap action = "None" (The VCVRack preset does not use local default values for mapped controls, instead it optionally allows you to double-tap to send a "set to default" command to the mapped control in the VCvRack module itself).

    - This preset also uses the new [v4.0 Preset Menu feature](https://docs.electra.one/userguide/presetmenu.html) to give quick access to secondary mapping and module navigation actions, so it is recommended to also configure a hardware button that is set to the ```Open Preset Menu``` action.  You can also just swipe down from the left side of the screen (see the [Electra One documentation](https://docs.electra.one/userguide/presetmenu.html#accessing-preset-menu) for more details), e.g:
 
      <img width="503" alt="image" src="https://github.com/user-attachments/assets/b56b2462-7361-47b7-9881-5791eca80e20" />

4. Either:

    4.1. For the **Electra One Mk II**, Load the ["VCV Rack 2" preset](https://app.electra.one/preset/4rIzUF8a60kXiYsyvlTN) from the Electra-One Preset Library into a free preset slot on your Electra One MK II controller.  Make sure your Electra-One MK II is connected to your computer via USB.

    4.2. For the **Electra One Mini**, Load the ["VCV Rack 2" preset](https://app.electra.one/preset/82jg4CbCoNzhixeBVXAc) from the Electra-One Preset Library into a free preset slot on your Electra One Mini controller.  Make sure your Electra-One Mini is connected to your computer via USB.

5. Add the Orestes-One module to a VCVRack patch.  It will automatically load a copy of the [factory module mapping library](https://github.com/rjsmith/rsbatech-modules/wiki/Factory-Module-Mapping-Library) (the mapped module count in the bottom right-hand corner should be greater than zero!)

6. Select the four MIDI Ports needed for 2-way communication with your Electra-One controller (the Electra-One USB port names might be different on your computer - they vary between mac, windows and linux):
   - e1 data port input = Electra Port 1 Channel 1
   - e1 data port output = Electra Port 1 Channel 1
   - e1 ctrl port input = Electra CTRL Channel 1
   - e1 ctrl port input = Electra CTRL Channel 1

7. Orestes-One will load and copy its [factory mapping library](https://github.com/rjsmith/rsbatech-modules/wiki/Orestes%E2%80%90One-Module-User-Guide#factory-mapping-library) into the module if the preset does not already have a mapping library selected.  The number label on the bottom right-hand corner shows the number of loaded mapped modules. 

8. The Electra-One "VCV Rack 2" preset should briefly show "Searching for compatible Orestes-One..." on Page 1, then display the current parameter mappings in the Orestes-One module. If there are none, this will just show a page with unmapped controllers.

**(For Electra One MK II Preset):**

9. Press the Electra-One  **[MENU]** button and select Page 12 "Select Module".

10. Page 12 "SELECT Module" will display any pre-mapped modules in your VCVRack patch that is in the loaded mapping library.  Press a module  button control on the Electra-One display to load that mapping into Orestes-One. 

11. Electra-One switches to Page 1. You can now start adjusting any of the first 36 controls which will immediately change the mapped VCVrack module parameter.

**(For Electra One Mini Preset):**

9. Press the "PREV MODULE" or "NEXT MODULE" preset hardware buttons (the 3rd and 4th Mini hardware buttons). Orestes-One will switch to the mapping of the prev/next module in your VCVRack patch (starting from the top-left module) that has a mapping in the loaded Orestes-One module mapping library. The mapping will also be sent to the E1 Mini, showing the first 8 controllable parameters for the mapped module.

10. Press the "Apply" preset hardware button (the 6th hardware button on the right-hand side). This switches the Orestes-One module to "Apply" mode.  Click on a target module in your VCVrack patch you want to control. If the module has an associated mapping in the factory mapping library, Orestes-One will load the mappings for that module and send them to the E1 Mini.


## More Information

See [Pages 1-6](https://github.com/rjsmith/rsbatech-modules/wiki/Electra-One-VCVRack-Preset-User-Guide#pages-1---6) for more details on how to use and navigate around the VCVRack patch. 

See [Settings Page (Page 11 of the preset](https://github.com/rjsmith/rsbatech-modules/wiki/Electra-One-VCVRack-Preset-User-Guide#page-11-settings) for some VCVRack preset - specific configuration options that can be saved to (& reloaded from) the device.

See the [Orestes One VCVRack module user guide](https://github.com/rjsmith/rsbatech-modules/wiki/Orestes%E2%80%90One-Module-User-Guide) for details on how to map VCVRack patches and modules, how to use the extensive factory module mapping library etc.
 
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




