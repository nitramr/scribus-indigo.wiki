## Nesting and Releations
![IndigoDock Scheme](https://cloud.githubusercontent.com/assets/15112256/20644436/71152664-b434-11e6-8900-a17114af2f0a.png)

## IndigoDockManager
The IndigoDockManager is a hidden helper and manage the communication between the host (QMainWindow) and the docks + communications between the docks and panels. Furthermore the IndigoDockManager manage the workspace layout, like dock orientation, amount of docks, etc. and can save or restore this state.

## IndigoDock
An IndigoDock based on QDockWidget. That allows an IndigoDock to work like a standard dock panel inside a QMainWindow. Ever IndigoDock holds a stack of IndigoPanels which can be visible or hidden inside the dock. Furthermore the dock store infos about panels, like panel order, visibility state, etc. It handles drop events if a panel hover the dock and can scroll to a panel if it will called. An additional widget and helper for the dock is an icon tab bar which can call a panel or allows an easy panel moving by drag and drop. Based on dock side of an IndigoDock inside of a QMainWindow the built-in layout manager will switch between horizontal and vertical layout and arrange the panels in a new direction.

## IndigoPanel
An IndigoPanel hold basicly the content widgets. Furthermore it stores self properties, like size (in different orientations). Every panel has two drag areas, first one on top (titlebar) which allows to drag out and move the panel (based on custom drag event) and on bottom/right a handle to control the size inside of a dock.