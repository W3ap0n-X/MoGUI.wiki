A Panel is the primary element used to house UI controls. These come in two basic forms, Toplevel panels, and subpanels.

# About Panels
Each panel has it's own self contained layout and maintains a list of it's child controls.

The panel is responsible for updating it's controls

When a panel is hidden, or disabled, it's child controls are not updated

## Types of Panels
### The Main Panel
Each instance of a MoGUI GUI comes with a main panel by default.  This is a toplevel panel that acts as the master controller for the entire GUI as well as it's other toplevel panels.

### Toplevel Panels
Toplevel Panels act as parent windows for controls and subpanels. 
Toplevel panels come with a header that includes a title a minimize button and a hide button 

### Sub Panels
Subpanels are panels that are embedded within another subpanel or toplevel panel. These can be used to effectively create sections. 
Subpanels have the option to include their own Header which will include a button to collapse the subpanel and pause it's control updates

## Layout


# Usage
## Adding panels
## Adding Controls