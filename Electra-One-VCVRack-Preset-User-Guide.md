User guide for the Electra One VCVRack preset. This is designed to work with the VCVRack Orestes-One module.

## Pages 1 - 6

![Page 1](https://github.com/rjsmith/rsbatech-modules/blob/main/images/E1VCVRackPresetModule.png?raw=true)

Each Orestes-One parameter mapping list (for either rack - level, or individual module) can have up to **216** mapped parameters, spread over the first six pages of 36 controls each.

When a new mapping is selected, the mapped E1 controls across the six pages shown the controlled VCVRack parameter label.  Unmapped E1 controls are hidden to tidy the screens up. You can only see the first 15 characters of each control label.

Each control page shows the name of the controlled VCVRack module (or "Rack mapping" for the special Orestes-One rack - level mapping) along the top.  If there are mapped controls on the page to the left or right of the current one, the top row shows "< PREV PAGE" or "NEXT PAGE >".

Twist the E1 pot for each mapped control you want to change. The E1 display will show the reported VCVRack module parameter value.

The E1 info field on the bottom right-hand corner of the display shows the current displayed module's position in the module selection grid (as shown on page 12). So "r=3/6,c=2/8" means the displayed module is on the third row of VCVRack modules (out of 6 rows with mapped modules), and is on the 2nd column on that row.

The E1 VCVRack preset implements extra functions by tapping different combinations of the 12 E1 pots (numbered 1 - 6 left to right on the top row, 7 - 12 on the bottom row):

| Pots  | Action |
| ------------- | ------------- |
| Double tap any single pot  | Resets the mapped VCVRack module parameter to its defined default value  |
| Single tap pots 1,2,3 together  | Navigates to Page 1  |
| Single tap pots 2,3,4 together  | Navigates to Page 2  |
| Single tap pots 3,4,5 together  | Navigates to Page 3  |
| Single tap pots 4,5,6 together  | Navigates to Page 4 ** |
| Single tap pots 7,8,9 together  | Navigates to Page 12 to change the mapped module |
| Single tap pots 8,9,10 together | Switches to the mapped VCVRack module to the **left** of the current mapped module |
| Single tap pots 9,10,11 together | Switches to the mapped VCVRack module to the **right** of the current mapped module |
| Single tap pots 10,11,12 together | Resets and displays all E1 controls (does not send any changes to VCVRack) |
| Single tap pots 1,2,7 together | Switches to the Orestes-One "Rack mapping" |
| Single tap pots 5,6,12 together | Remotely sets Orestes-One to "Apply" mode - click on a module in VCVRack to switch the mapping to it |

** Use the standard E1 page switch button to switch to control pages 5 & 6.

## Page 12 Module Grid Selection


## Pages 7 - 11

For now, these pages are left empty, reserved for future use. Maybe for custom controls, x / y grids etc.