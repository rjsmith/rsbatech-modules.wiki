This is the user guide of the Orestes-One VCV Rack module.

> [!NOTE]
> Orestes-One is a customised version of the excellent [MIDI-CAT](https://library.vcvrack.com/Stoermelder-P1/MidiCat) module from stoermelder.  Please see the [MIDI-CAT documentation](https://github.com/stoermelder/vcvrack-packone/blob/v2/docs/MidiCat.md) for more details on its basic mapping operations, per-parameter settings and so on.  This guide focuses on the changes made on top of the MIDI-CAT module that makes it work with the [Electra-One](https://electra.one/) controller.

> [!IMPORTANT]
> A large proportion of Orestes-One code was directly copied from the Stoermelder plugin-one codebase. But please do not contact stoermelder for support of Orestes-One! Any issues or bugs in Orestes-One are absolutely the responsibility of RSBATechModules!

## Changes to MIDI-CAT features

Unless otherwise stated below, all of the [MIDI-CAT features](https://github.com/stoermelder/vcvrack-packone/blob/v2/docs/MidiCat.md#additional-features) (up to [packOne v2.0.0-beta4](https://github.com/stoermelder/vcvrack-packone/blob/v2/CHANGELOG.md#20beta4) at time of writing this version of the wiki) are supported.

* Removed MIDI CC7 and MIDI Note mapping
* Added two more required MIDI port selections
* Combined the MIDI-CAT-MEM expander controls into the Orestes-One module widget
* Removed the "Map module (left)" right-click mapping option, to help cut down the size of the context menu list.
* Removed importing presets from VCV MIDI-MAP
* An active mapping slot can be unmapped by hitting the CTRL + SPACE-key while hovering the mouse over MIDI-CAT
* The functionality in the MIDI-CAT-MEM expander was folded into the Orestes-One module and then extended.
* Orestes-One does NOT provide expanders or support use with the MIDI-CAT expanders (expander - supporting code in MIDI-CAT was removed from Orestes-One)

