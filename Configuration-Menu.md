This menu is the right sliding(or overlaying menu for screen width size less than 1400px) menu of the dashboard, normally hidden.This menu can be opened or closed by clicking the configuration(hamburger)icon.
The following are the main elements in the configuration menu.
Qwidgets
User Administration
Documentation

## Qwidgets
This element in the configuration menu has the following sub elements.

### Add Qwidget
This element displays a list of all the available qwidget names with an icon. The qwidgets presently available for the user to execute are as follows:
* Line Plot
* Data Table
* 3D Model
* Ground Track
* Clock
* Data Log
* Alarm Panel
* System Map
* Command
* Timeline
On click on the widget name from the list, the dashboard is populated with the qwidget.

### Save Layout
This element is used to save a layout of qwidgets. On click on this element, a prompt dialog box is opened asking user to enter the name for the layout.On successful save,the layout name appears in the load layout list.

### Load Layout
This element displays a list of saved layouts for the current mission.On click on any layout name, the dashboard is populated with the qwidgets in that layout and the page title is changed to the layout name.

###  Clear
This element is used to clear a given layout for a given session.Note: Clearing a saved layout does not clear from the database.All changes have to be saved to be displayed in the database.

## User Administration
* The Admin(Mission Director) has the role to assign roles to a any user.The first user to log in to Quindar application has mission director role(admin).
* There can be more than one Mission Director in the application, but there should be at least one Mission Director at all times.
* User Administration option is only available for Mission Director.On click on this option, a modal is opened which displays a dropdown to select a user and below it are the allowed roles to be assigned for the user.
   * The dropdown will display all the user names and their email address.
   * The allowed roles are the roles in the table above.The Mission director can assign one or many roles to a user and click Save to save those roles for the user.These roles are then available for the user to switch.

## Documentation
This element in the configuration menu is used to guide the user.It has the following elements

### README 
On click on this element, a modal opens displaying the user guide on github.
### CONTRIBUTING
On click on this element, a modal opens displaying the developer's guide on github.