This is the user guide of the Orestes-One VCV Rack module.

> [!NOTE]
> Orestes-One is a customised version of the excellent [MIDI-CAT](https://library.vcvrack.com/Stoermelder-P1/MidiCat) module from stoermelder.  Please see the [MIDI-CAT documentation](https://github.com/stoermelder/vcvrack-packone/blob/v2/docs/MidiCat.md) for more details on its basic mapping operations, per-parameter settings and so on.  This guide focuses on the changes made on top of the MIDI-CAT module that makes it work with the [Electra-One](https://electra.one/) controller.

> [!IMPORTANT]
> A large proportion of Orestes-One code was directly copied from the Stoermelder plugin-one codebase. Please do not contact stoermelder for support of Orestes-One.  Any issues or bugs in Orestes-One should be reported on this repo, thanks.

## Orestes-One Main Context Menu
### MIDI-CAT Options

| Menu Option | Action |
| ----------- | ------ |
| **Panel**    | Select light or dark UI theme  |
| **Preset Load** | Change what mapping list data is imported from a loaded Orestes-One preset |
| **Precision**  | Sets the feedback message rate back to Electra-One |
| **Mode** | Set the parameter mapping mode between normal "Operating" and "Locate and indicate", useful for checking which module parameter is mapped |
| **Re-send MIDI feedback** | Manually send mapping snapshot to Electra One, shouldn't be necessary in normal operation |
| **User interface** | UI settings |
| **Scroll to module** | **(Added)** Optionally centre rack viewport on selected module |
| **Status overlay** | Toggle the mapped parameter value overlay on the VCV Rack UI |

### Parameter Mapping

| Menu Option | Action |
| ----------- | ------ |
| **Automap this rack** | One-click parameter mapping for every module in the VCV Rack patch. See [Automapping](https://github.com/rjsmith/rsbatech-modules/wiki/Orestes%E2%80%90One-Module-User-Guide#automapping) below. |
| **Map module (select)** | Choose how to add parameters to the active mapping list, then select a module. Its parameters will be added to the mapping list where you can then map to Electra One controls on pages 1-6 of the VCVRack E1 preset |
| **Add module to library** | This lists the module(s) for parameters in the active mapping list. Selecting one adds the mapped parameters for that module to the [Mapping Library](https://github.com/rjsmith/rsbatech-modules/wiki/Orestes%E2%80%90One-Module-User-Guide#mapping-library) |
| **Save rack - level mapping** | This saves the current mapping list as a special [Rack - level mapping](https://github.com/rjsmith/rsbatech-modules/wiki/Orestes%E2%80%90One-Module-User-Guide#rack---level-mapping) (overwriting an existing rack-level mapping, if defined).  |
| **Clear Mappings** | Clears the mapping list. Does not affect the Mapping Library |
| **Apply module mapping** | Turns on the apply mode. Then select a module in the VCV Rack patch. If it has a mapping in the Mapping Library, it will be written into the active mapping list and sent to Electra-One |
| **Apply rack-level mapping** | Switches the active mapping list to the saved rack-level mapping |

### Mapping Library

| Menu Option | Action |
| ----------- | ------ |
| **Autosave changes into mapping library** | If on, it will immediately save any new or amended module mappings into the [Mapping Library](https://github.com/rjsmith/rsbatech-modules/wiki/Orestes%E2%80%90One-Module-User-Guide#mapping-library) JSON file |
| **Manage library mapping** | Lists all of the VCV Rack Plugins and modules in the current loaded [Mapping Library](https://github.com/rjsmith/rsbatech-modules/wiki/Orestes%E2%80%90One-Module-User-Guide#mapping-library). You can delete and export module mappings here |
| **Import module mappings from file** | Select a JSON library file to import module mappings from into the loaded [Mapping Library](https://github.com/rjsmith/rsbatech-modules/wiki/Orestes%E2%80%90One-Module-User-Guide#mapping-library). |
| **Import module mappings from factory library** | Import mappings from the Orestes-One [factory mapping library](https://github.com/rjsmith/rsbatech-modules/wiki/Orestes%E2%80%90One-Module-User-Guide#factory-mapping-library) file |
| **Save mapping library...** | Manually save the loaded mapping library to a mapping library JSON file |
| **Change mapping library** | Select a different mapping library JSON file to load into Orestes-One |
| _mapping library filename_ | Shows the filename of the current loaded [Mapping Library](https://github.com/rjsmith/rsbatech-modules/wiki/Orestes%E2%80%90One-Module-User-Guide#mapping-library) JSON file |

## Orestes-One Mapping List Context Menu

Right-clicking on any row in the main mappings list shows a per-parameter context menu. This lets you add slew and range changes to each mapped parameter.  It is identical to the MIDI-CAT per-parameter menu (except it only handles 14 bit NPRN values 0..16383). 

## Mapping Library 

Orestes-One holds a library of per-module parameter mappings in internal memory. Once loaded, you will be able to control any instances of mapped modules in the current VCVRack patch from your Electra-One. 

The library is loaded from a JSON file into Orestes-One memory, and can be automatically and / or manually dumped back into the same file.  You can also:

* Load a different library file
* Import module mappings into your current library from other Orestes-One library files (so people can curate and share their own mappings)
* Import module mappings from the Orestes-One [factory mapping library](https://github.com/rjsmith/rsbatech-modules/wiki/Orestes%E2%80%90One-Module-User-Guide#factory-mapping-library) file
* Export mappings for modules in a single VCVRack plugin into a new library file

> [!WARNING]
> Orestes-One presets and saved VCVRack patch data only store the path to a local mappings library file, not the mappings themselves. When you open a VCVRack patch with a saved library filepath, add an Orestes-One module to a patch, or switch Orestes-One presets, the library file is read and loaded into Orestes-One.  If you want to re-open a patch with exactly the same mapped modules available every time, it is suggested you make a copy of the library file and save it alongside the .vcv file, then select it in the Orestes-One in that patch and then save the patch again. 

## Automapping

Orestes-One (directly) copies the manual parameter mapping capabilities from Stoermelder's MIDI-CAT module.  This is great if you want to hand-craft parameter layouts across the six pages of 36 controls each on the Electra-One (which will saved in the mapping library for re-use in any other patch that loads the same library file). 

However, to help speed that workflow up if you are OK just to have the controls mapped in order that they are defined in the code of a given VCVRack module across the Electra-One controls starting from the top of page 1, then use the Automap functions:

* You can automap all the parameters of a single module and add that to your module library. Automapped modules show up in the "Manage library
mappings" list with a **(A)** after the module name. 
* You can automap all the parameters of **all* the modules in a patch in one go. You can decide to either skip any modules that you already have mappings for in your current loaded library, or overwrite them with the new automapped ones.

## Rack - Level Mapping
Designed to let you switch between a single rack patch - level mapping, and individual module mappings. This works really well for patches that use the [MindMeldModular PatchMaster](https://library.vcvrack.com/MindMeldModular/PatchMaster) to create performance controls.

Map the PatchMaster controls to up to 216 Electra-One controls in pages 1-6, then save that as the rack-level mapping. The rack-level mapping is saved with the VCV rack patch and Orestes-One presets.  You can now play the patch via Electra-One and the PatchMaster performance controls.  But you can load the mapping for any individual mapped module at any time (e.g. from page 12 of the E1 VCVrack preset), then switch back to the rack-level mapping again.

## Changes to MIDI-CAT features

Unless otherwise stated below, all of the [MIDI-CAT features](https://github.com/stoermelder/vcvrack-packone/blob/v2/docs/MidiCat.md#additional-features) (up to [packOne v2.0.0-beta4](https://github.com/stoermelder/vcvrack-packone/blob/v2/CHANGELOG.md#20beta4) at time of writing this version of the wiki) are supported.

* Removed MIDI CC7 and MIDI Note mapping, replaced with packed 14bit sysex messages
* Added two more required MIDI port selections, for Electra-One's CTRL MIDI ports
* Combined the MIDI-CAT-MEM expander controls into the Orestes-One module widget
* Removed the "Map module (left)" right-click mapping option, to help cut down the size of the context menu list.
* Removed importing presets from VCV MIDI-MAP
* An active mapping slot can be unmapped by hitting the CTRL + SPACE-key while hovering the mouse over MIDI-CAT
* The functionality in the MIDI-CAT-MEM expander was folded into the Orestes-One module and then extended.
* Orestes-One does NOT provide expanders or support use with the MIDI-CAT expanders (expander - supporting code in MIDI-CAT was removed from Orestes-One)

## Factory Mapping Library

Orestes-One comes with a [factory mapping library JSON file](https://github.com/rjsmith/rsbatech-modules/blob/main/presets/OrestesOne/factory-midimap-library.json). When you first open Orestes-One after installing it for the first time, Orestes-One will copy the factory mapping library into the Orestes-One Rack user folder with the name "mapping-library.json" to get you started.

Future versions of Orestes-One may include additional module mappings in its factory library.

Module Mappings included in the factory mapping file:

| Plugin      | Module | Last updated in Orestes-One version |
| ----------- | ------ | ---------------------------- |
| Airwindows Suite For Rack v2.11.0 | All | 2.0.0-alpha1 |
| Alright Devices v2.1.0 | All | 2.0.0-alpha1 |
| Audible Instruments v2.0.0 | All | 2.0.0-alpha1 |
| Befaco v2.7.1 | All | 2.0.0-alpha1 |
| Bogaudio v2.4.45 | All | 2.0.0-beta2 |
| ChowDSP v2.0.1 | All | 2.0.0-beta3 |
| CV Funk v2.0.8 | Pressed Duck | 2.0.0-beta6 |
| Doepfer v2.0.3 | A-124 VCF5 Wasp Filter | 2.0.0-alpha1 |
| FLAG Free v2.2.5 | All | 2.0.0-beta3 |
| Impromptu v2.4.3 | Clkd<br>Clocked | 2.0.0-alpha1 |
| Mindmeld v2.4.0 | AuxSpander<br>AuxSpanderJr<br>BassMaster<br>BassMasterJr<br>EqMaster<br>MasterChannel<br>Mixmaster<br>MixMasterJr | 2.0.0-alpha1 |
| Minimal Friction v2.1.0 | Kanon | 2.0.0-beta3 |
| NANO Modules v2.3.6 | All | 2.0.0-beta3 |
| Nonlinear Circuits v2.2.0 | All | 2.0.0-beta3 | 
| ProkModular v2.0.3 | All | 2.0.0-beta5 |
| Stochastic Telegraph v2.0.17 | Drifter<br>Fuse<br>Memory<br>Ruminate<br>Fixation>br>Embellish<br>Venn | 2.0.0-beta6 |
| SurgeXT v2.2.4.0 | All | 2.0.0-beta6 |
| Valley v2.4.5 | All | 2.0.0-beta3 |
| VCV Core v2.5.2 | Audio 2 | 2.0.0-alpha1 |
| VCV Drums v2.1.10 | All | 2.0.0-alpha1 |
| VCV Free v2.5.2 | All | 2.0.0-alpha1 |
| VCV Pro v2.2.0 | Chorus<br>Compressor<br>Convolver<br>Flanger<br>Phaser<br>Reverb<br> | 2.0.0-beta5 |
| VCV Recorder v2.0.3 | Recorder | 2.0.0-alpha1 |
| Venom v2.7.0 | Knob5 | 2.0.0-alpha1 |
| Vult Compacts v2.0.13 | All | 2.0.0-beta4 |
| Vult Modules v2.0.13 | All | 2.0.0-beta4 |
| Vult Mysteries v2.0.13 | All | 2.0.0-beta4 |



