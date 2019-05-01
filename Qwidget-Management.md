## Qwidgets
Widgets in Quindar are called Qwidgets. The dashboard contains Qwidgets laid out in a grid format by the user. A user can add Qwidgets to the layout grid, drag the Qwidgets around, delete Qwidgets, save, load and clear the grid layout from the [Configuration Menu](https://github.com/AudacySpace/quindar-ux/wiki/Dashboard-:-Configuration-Menu). 

### Add Qwidget
This element displays a list of all the available qwidget names with an icon. The qwidgets presently available for the user to execute are as follows:

On click on the widget name from the list, the dashboard is populated with the qwidget.

### Save Layout
This element is used to save a layout of qwidgets. On click on this element, a prompt dialog box is opened asking user to enter the name for the layout.On successful save,the layout name appears in the load layout list.

### Load Layout
This element displays a list of saved layouts for the current mission.On click on any layout name, the dashboard is populated with the qwidgets in that layout and the page title is changed to the layout name.

###  Clear
This element is used to clear a given layout for a given session.Note: Clearing a saved layout does not clear from the database.All changes have to be saved to be displayed in the database.

A Qwidget template contains the following elements:
* Widget header
    * Name
    * Settings Icon
    * Trash Icon
    * Maximize Icon

* Widget layout 
    * Main Layout: This is main view layout of the widget displaying the main content(e.g satellite model in 3D Satellite model Qwidget, World Map in Ground track qwidget etc).The default widget layout in a Qwidget is the main layout.
    * Settings: This menu is used to configure/select data required for the qwidget execution.
    * Delete: This menu is used to delete the qwidget from the dashboard.

Following are a list of Qwidgets - 
* [Line Plot](https://github.com/AudacySpace/quindar-ux/wiki/Line-Plot-Qwidget)
* [Data Table](https://github.com/AudacySpace/quindar-ux/wiki/Data-Table-Qwidget)
* [3D Model](https://github.com/AudacySpace/quindar-ux/wiki/3D-Satellite-Model-Qwidget)
* [Ground Track](https://github.com/AudacySpace/quindar-ux/wiki/Ground-Track-Qwidget)
* [Clock](https://github.com/AudacySpace/quindar-ux/wiki/Clock-Qwidget)
* [Data Log](https://github.com/AudacySpace/quindar-ux/wiki/Data-Log-Qwidget)
* [Alarm Panel](https://github.com/AudacySpace/quindar-ux/wiki/Alarm-Panel-Qwidget)
* [System Map](https://github.com/AudacySpace/quindar-ux/wiki/System-Map-Qwidget)
* [Command](https://github.com/AudacySpace/quindar-ux/wiki/Command-Qwidget)
* [Timeline](https://github.com/AudacySpace/quindar-ux/wiki/Timeline-Qwidget)

