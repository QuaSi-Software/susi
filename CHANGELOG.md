# SUSI changelog

Development of SUSI started with a prototype based on streamlit and a framework called streamlit-flow, based on React Flow. Eventually it was decided to forego streamlit and re-implement the existing functionality of the prototype directly in React Flow. This re-implementation did not follow versioning and therefore the first version of this repository starts with 1.0.0.

## v1.0.0

The first release of SUSI with a whole number of features:

#### **Canvas & Workflow Management**

- Interactive canvas for designing energy system configurations
- Drag-and-drop interface to add components to the canvas
- Pan and zoom navigation controls for canvas exploration
- Auto-layout feature to automatically arrange components on the canvas

#### **Component Management**

- Add components from a categorized sidebar menu
- Double-click or right-click components to edit their parameters
- Edit node parameters with type-specific widgets and validation
- Duplicate individual components with automatic renaming
- Delete individual components
- Delete all components at once

#### **Multi-Component Operations**

- Select multiple components on the canvas
- Delete, duplicate, or group multiple selected components simultaneously
- Create group nodes to organize and nest components hierarchically
- Automatic parent-child management when dragging nodes into groups

#### **Connections & Medium Flow**

- Connect components with edges (connections)
- Support for different edge types (styles) for visualization
- Delete individual connections via context menu
- Bus component for handling multiple connections of the same medium
- Medium validation to ensure compatible connections between components

#### **Medium Management**

- Create custom mediums (representing flows like electricity, heat, gas, etc.)
- Edit medium names and colors
- Delete mediums (with automatic cleanup of affected connections)
- View available mediums and their assigned colors

#### **Configuration & Import/Export**

- Export complete project configurations as JSON files
- Import previously saved configurations from JSON
- Preserve component positions and settings on export/import
- Auto-layout feature for imported configurations without position data

#### **Validation & Error Handling**

- Real-time validation of component inputs and configuration
- Visual warnings for invalid or missing parameters
- "Find Issue" feature to locate components with validation errors
- Error notifications displayed in overlay and context menus

#### **Undo & History**

- Undo previous actions with undo button
- Action history tracking throughout the session

#### **Customization & Settings**

- Light and dark theme switching
- Locale selection (US and German) for number and date formatting
- UAC prefix customization for component naming
- Edge type selection for visual preferences

#### **User Interface & Help**

- Built-in instructions and getting started guide
- Links to external ReSiE documentation
- Project information menu
- Responsive sidebar with multiple menu options (Components, Mediums, Parameters, Import/Export, Instructions, Settings, Project Info)

## v1.1.0

- Control Modules and Parameter Menus have been added to Edit Component Module
- New Widgets:
    - Component UAC
    - List of Component UACs
    - List of Floats and strings
- UI and styling fixes and improvements

## v1.2.0

- Node Handles, whose mediums are invisible due to a conditional, are also hidden and cannot connect to edges
- Fixed bug: on bus delete and undo with undo button, energy flow, input/output order are now restored properly

## v1.2.1

- Implemented a set of Playwright tests to be checked automatically to merge a new branch
    - Has title: a basic check to see if the page has loaded correctly
    - Open Edit Component Modal: drag a node in and double click it to open the modal
    - Change Group Node Name
    - Dragging some Nodes onto the Pane
    - Undo Create Node
    - Import Export: import a configuration json and export it and check that the file is the same
    - Check delete Edges on Medium Change
    - Import a file with an invalid connection Bus --> Grid Supply
- Improved error handling on import to fix several issues
- Fix an issue with inconsistent number comparisons in validation
- Fix that it was possible to enter a node UAC containing whitespace, which is not a valid UAC for ReSiE simulations

## v1.2.2

- Bug Fixes:
    - null strings from the API are changed to empty strings.
    - Chrome issue with datepicker, where keyboard input gave the year 5 digits instead of switching to the hour input.
    - Mutex issues didn't show up in economic or emissions section until something is changed.

## v1.2.3

- Fix broken app initialisation and importing due to updates of parameter API to ReSiE v1.1.0

## v1.2.4

- UI updates
    - Edit Component Modal now has the component type and a link to the documentation in the header
    - There's a warning message if the user sets the component name to be empty or a duplicate of another component
- Fixes:
    - issues with economic and emissions inputs are checked for when they are economic/emissions are enabled in the sidebar
    - at_least_one issues cause a warning icon on the save button and component itself
    - at_least_one validations and mutex conditionals not working correctly with boolean parameters

## v1.2.5

- Fix: When a value in the sidebar Resie Parameter menus is updated, it is automatically included. That isInclude status was not persisting when the user left the menu and returned.

## v1.2.6

- Added support for is_no_empty_string validation
- Adjust UI to have enough room for long input names

## v1.2.7

- Update dependencies and remove npm vulnerabilities

## v1.2.8

- UI Changes:
    - General Parameters were taken out of submenu and are in the main section of the menu dropdown
    - Settings, Instructions, and Project Info Menus are opened via UI buttons in the top right side of the Reactflow panel.
    - General Parameters, Settings, Instructions, and Project Info open as a Modal instead of in the sidebar
    - Import/Export Menu was taken out of the sidebar and was replaced with an Import and Export Button in the top left section of the reactflow panel. They now use local json files instead of a text area.
- Pressing the enter key closes modals.
- Number Inputs are now text inputs, so chrome does not use decimal commas on European computers
- "Emissions" Menu was renamed "Emissions Settings"
- Mediums are now always required in SUSI to avoid mismatching edge confusion

## v1.2.9

- UI Changes:
    - Switched Import and Export symbols