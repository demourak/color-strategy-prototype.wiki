# Functional Requirements
## Initial Setup
1. When the program is first loaded the user needs to click on the file menu and select ‘New’.
2. A window will appear prompting for the database file the software will be working off of.
3. After the database is selected and ‘OK’ is pressed the program will query the database and load all relevant flight data into the application.
4. A representation of a map of the United States of America will be loaded into the graphical user interface.  

## Picking Information
1. A window will appear prompting for if the user would like information displayed in a heat-mapping or by category.
2. GUI options available will be used to limit the amount of data displayed.
  1. Flight Information - A list of all plane's who's flight information will be queried. This will have the ability to have multiple planes selected to display flight path information about those planes.
  2. Airport Query - All airports in selected will be displayed on the map.
    - A list of all arrival airports designated by their unique airport code. 
    - A list of all departure airports designated by their unique airport code.
  3. Altitude Constraints - Flight information has the ability to be displayed between specified altitudes to remove clutter and allow for easier distribution of heat-mapping values.
    - The lowest altitude that the analyst would like to be displayed.
    - The highest altitude that the analyst would like to be displayed.

## Visual Modification of Data
1. Software will be passed information and visually display information depending on analysts's constraints.
  1. Heat-mapping of data will allow flight paths to be displayed a different shade of color based on their relative altitude during flight. The color will range from light to dark as the airplane ascends or descends.
  2. Categorical mapping of data will allow different flight paths to assigned different colors. Base colors will be selected by the software as the best possible color given all other colors.
    - The color of each flight path may be changed by analyst using the GUI. Colors can be picked from a selection of colors available, or allow analyst to define their own colors.  

## Final Display
1. After data is entered and constraints are refined by the user the 'Ok' button is pressed on the GUI, and the final display of data is overlaid onto the map.
  - Flight paths are designated by their respective color or shading.
  - Airports are designated with a dot in their respective locations.

## Navigation of Map
1. Zoom - Users will be able to zoom into and out of the map using the mouse wheel.
2. Pan - Users will be able to click and drag the mouse in order to move spatially on the map. 
3. Rotate - Users will be able to use the keyboard arrow keys to rotate the map.