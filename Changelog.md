**1.2.8 (2021-04-09)**
* Fixed errors when not dragging over a mesh.

**1.2.7 (2018-12-14)**
* Fixed that the in-view message displayed the modifier-keys in the wrong order.
* Fixed some code typos.

**1.2.6 (2018-10-29)**
* Fixed that the menu items are not correctly added in Maya 2016.

**1.2.5 (2018-10-23)**
* Updated the icon to SVG.

**1.2.4 (2018-10-14)**
* Added a preference for the in-view message (place reflection and quick zoom).
* Quick zoom: Improved panning accuracy at different viewport sizes.

**1.2.3 (2018-10-09)**
* Added an in-view message when the tool is active.

**1.2.2 (2018-10-07)**
* In case the menu item cannot be added to the modify menu a new menu gets created after the last.
* Fixed an incompatibility when calling the tool from another module.
* Adjustments to the option box.
* Added the quick zoom tool.

**1.2.1 (2018-10-05)**
* Reversed the speed modifiers shift and ctrl to be more inline with the default Maya navigation (channel box).
* Having no placing object selected is now only a warning.
* Added a method to read the version.

**1.2.0 (2018-10-04)**
* Added the option to define the axis which should aim towards the point of reflection.
* Added the options to either affect just the translation or the rotation of the placing object.
* Added a standard Maya option dialog for setting tool preferences.
* Added a menu item in the default Maya modify menu.

**1.1.0 (2018-10-03)**
* Added a second speed mode which is accesible by pressing the control key (shift: slow, control: fast)
* Changed the optionVar names to reflect the new speed settings.
* The executing _place() method now directly receives the modifier key instead of just a boolean to turn move mode on or off.
* Fixed a stutter during the placing when the object to place moved under the cursor and gets picked as the object to drag on.

**1.0.0 (2018-10-02)**
* Initial version.