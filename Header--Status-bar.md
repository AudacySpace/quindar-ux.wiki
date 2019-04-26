The Header of the dashboard has the following elements.

Quindar Logo
Mission Icon and Name
Status  Icons
Mission Time
User Name and Role
User Menu
Configuration menu icon - Hamburger icon

## Quindar Logo
* This logo is the left most element displayed on the dashboard header
* The logo is in regular size for larger screen displays (starting from tablet screen size).
* For mobile screens, Quindar’s ‘Q’ icon is displayed on the header.
* Quindar Logo is clicked to toggle the Data menu(left side navigation menu used for data selection).

## Mission Icon and Name
* This element is the selected mission icon and mission name from the mission selection menu(available after login).
* For larger screen sizes(starting from tablet screen size),both mission icon and mission name are displayed beside quindar logo.
* For mobile screens, only the mission icon is displayed on the left of status icons.

## Status Icons
* These icons inform the user of the status of satellite, ground station's gateway proxy, mega proxy and database every second.They are displayed to the right of mission icon.
* The first icon from the left is satellite icon informing the status of satellite.The satellite icon should remain green as long as the latest telemetry data point in the database is less than 1 second old.
* The second icon from the left is ground station’s source icon informing the status of gateway proxy.The ground station (source) icon, should remain green as long as the mega proxy application is receiving data from all defined data sources.
* The third icon from the left is mega proxy informing the status of mega proxy.The mega proxy icon should remain green as long as the proxy application is running on the quindar server. 
* The last icon is the database informing the status of database server where the telemetry is stored.The database icon should remain green as long as there is a response from the query call.
* Color code for each icon at a give point of time can be one of the following.
  * Red (Hex color code: #FF0000)
  * Blue (Hex color code: #71A5BC)
  * Green (Hex color code: #12C700)
  * Grey (Hex color code: #CFCFD5)

### If query to the database fails or if database is down or if the connection to the database fails 
* Satellite icon is grey.
* Ground Station icon is grey.
* Mega proxy icon is grey.
* Database icon is red.

### If mega proxy application stops receiving telemetry data from the ground station the ground station icon is red and database icon is stale blue indicating it is running and sending stale data.
* Satellite icon is grey.
* Ground Station icon is red.
* Mega proxy icon is green.
* Database icon is blue.

### In case of simulator, if mega proxy application stops receiving telemetry data and only receives timestamp, then satellite icon is red and database icon is stale blue indicating it is running but contains stale data.
* Satellite icon is red.
* Ground Station icon is green.
* Mega proxy icon is green.
* Database icon is blue.

### If telemetry data received is empty.
* Satellite icon is red.
* Ground Station icon is green.
* Mega proxy icon is green.
* Database icon is green.

### If mega proxy application is not running.
* Satellite icon is grey.
* Ground Station icon is grey.
* Mega proxy icon is red.
* Database icon is green.

### If every connection is able to send and receive data.
* Satellite icon is green.
* Ground Station icon is green.
* Mega proxy icon is green.
* Database icon is green.

## Mission Clock
This clock represents the mission time. It displays real time clock in case of real time missions and displays the timestamp fetched from the telemetry data point every second, if it is a simulated mission. This element is a UTC timestamp displaying the days, hours, minutes, seconds of the mission timestamp. It is displayed to the right of status icons.

## User Name and Role
* This is the logged in user's name and callsign(user role acronym).The default role for any user is Observer with a callsign 'VIP'.
* The username and role are displayed on the right side of the mission time for larger screens.For tablet and mobile screens the username and role do not appear on the header, instead there are displayed in the configuration menu.

## User Menu
* This is a dropdown menu which is shown when username is clicked.
* For larger screens, this menu has logout and settings options for any user.For tablet and mobile screens, only logout option is available in the configuration menu.
* The logout button is used to logout of the session.On click on logout, the user is prompted to save the layout.The layout is saved on click on OK and then session is closed or on cancel on the prompt dialog box ,the layout is not saved and the session is closed.
* On click on settings from the dropdown menu a dialog box is shown to switch roles.This dialog displays all the available roles for the user.The user can select any role from the available roles and click on Save to switch to new role.Single selection for roles is enabled using radio buttons.
* User settings is not available for tablets and mobile screens as user is not allowed to change his role in these screens and the role is always observer(VIP) for these screens.