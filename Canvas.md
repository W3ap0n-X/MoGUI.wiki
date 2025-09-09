A Canvas is the base UI area housing all the panels and controls for a MoGUI GUI. 


# Properties
## Main (The main panel)
Each instance of a MoGUI GUI comes with a main panel by default.  This is a [Toplevel panel](https://github.com/W3ap0n-X/MoGUI/wiki/Panel#toplevel-panels) that acts as the master controller for the entire GUI as well as it's other toplevel panels.
### Header
The header of the main panel works very similarly to the main panel of other toplevel panel headers with one key difference.
The hide button of the Main panel hides the canvas which will hide the main panel and all other child/toplevel panels associated with the gui.

## PluginName
The Name used to differentiate and identify a Gui and it's children

## Meta
The Style and configuration data that will be passed down to any child panels by default.




***
```mermaid
classDiagram
    namespace MoGui{
        class GUI{
            Meta
            Name
            Obj
            Main:MainPanel
            Panels[]
            AddPanel()
            Update()
        }
        class Panel{
            Meta
            Obj
            Header:PanelHeader
            Container:PanelContainer
            Components[]
            Rows[]
            AddRow()
            AddCol()
            AddControl()
            Update()
        }
        class PanelHeader{
            Title
            minimize()
            hide()
        }
        class PanelContainer{

        }
        class MainPanel{
            MainPanelHeader
            PanelContainer
        }
        class MainPanelHeader{
            Gui.Name + Title
            hide()
        }
        class Row
        class Column
        class Control
    }
    namespace UnityUI{
        class Canvas{
            isActive
            hide()

        }
        class UnityUI.Panel{
            
        }
        class UnityUI.PanelContainer{
            
        }
        class UnityUI.HorizontalLayoutGroup{
            
        }
        class UnityUI.VerticalLayoutGroup{
            
        }
        class UnityUI.GameObject{
            
        }
    }

GUI "Canvas"-->"Canvas"  Canvas : Obj
GUI "Panels[]"-->"Panel" Panel :AddPanel()
Panel--|>MainPanel
GUI "Main"-->MainPanel
Panel "Container" -->PanelContainer
Panel "Header" -->PanelHeader
MainPanel "Header" -->MainPanelHeader
MainPanel "Container"-->PanelContainer
PanelHeader--|>MainPanelHeader
PanelContainer-->Row
Row-->Column: AddCol()
Column-->Control: AddControl()
PanelHeader-->PanelContainer :hide()
MainPanelHeader-->Canvas:hide()
Panel "Rows[]"-->Row : AddRow()
Panel -->Column : AddCol()
Panel -->Control : AddControl()
MainPanel "Rows[]"-->Row : AddRow()
MainPanel -->Column : AddCol()
MainPanel -->Control : AddControl()
Row-->Control:AddControl()
Panel-->UnityUI.Panel:Obj
MainPanel-->UnityUI.Panel:Obj
PanelContainer-->UnityUI.PanelContainer
UnityUI.Panel-->UnityUI.PanelContainer
Canvas-->UnityUI.Panel
Row-->UnityUI.HorizontalLayoutGroup
UnityUI.PanelContainer-->UnityUI.HorizontalLayoutGroup
Column-->UnityUI.VerticalLayoutGroup
UnityUI.HorizontalLayoutGroup-->UnityUI.VerticalLayoutGroup
UnityUI.VerticalLayoutGroup-->UnityUI.GameObject
Control-->UnityUI.GameObject
```