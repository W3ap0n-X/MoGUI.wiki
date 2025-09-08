A Panel is the primary element used to house UI controls. These come in two basic forms, Toplevel panels, and subpanels.

# About Panels
Each panel has it's own self contained layout and maintains a list of it's child controls.

The panel is responsible for updating it's controls

When a panel is hidden, or disabled, it's child controls are not updated

## Types of Panels

### Toplevel Panels
Toplevel Panels act as parent windows for controls and subpanels. 
#### Header
Toplevel panels come with a header that includes a title a minimize button and a hide button.
If the panel is minimized or hidden, updates to it's child controls are paused.

### Sub Panels
Subpanels are panels that are embedded within another subpanel or toplevel panel. These can be used to effectively create sections. 
#### Header(optional)
Subpanels have the option to include their own Header with a minimize button to collapse the subpanel
If the panel is minimized, updates to it's child controls are paused.

### [The Main Panel](https://github.com/W3ap0n-X/MoGUI/wiki/Canvas#main-the-main-panel)

## Container
The Container of a panel is the area where controls will be displayed and is the toplevel of the panel's layout

### Scrollable Content
#### Toplevel Panels
Toplevel panel containers are all scrollable to ensure best size and fit of content with minimal required user action.

#### Sub Panels
The container includes an option to add a scrollarea which will cause the subpanel to size based on it's layout container.
By default the scrollarea is not included and the panel will size based on it's child controls so keep this in mind when adding a scroll area as you may need to adjust the row of the subpanel to see scrollable content.


### [Layout](https://github.com/W3ap0n-X/MoGUI/wiki/Layout)

# Usage
## Adding panels
## Adding Controls