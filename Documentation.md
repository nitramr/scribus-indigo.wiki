# Sheme
![IndigoDock Scheme](https://cloud.githubusercontent.com/assets/15112256/20644436/71152664-b434-11e6-8900-a17114af2f0a.png)

## IndigoDockManager
The IndigoDockManager is a hidden helper and manage the communication between the host (QMainWindow) and the docks + communications between the docks and panels. Furthermore the IndigoDockmanager manage the workspace layout, like dock orientation, amount of docks, etc. and can save or restore this state.

## IndigoDock
An IndigoDock based on QDockingWidget. That allows an IndigoDock to work like a standard dock panel inside a QMainWindow. Ever IndigoDock holds a stack of IndigoPanels which can be visible or hidden inside the dock. Furthermore the dock store infos about panels, like ordering. It handles drop event if a panel hover the dock and scroll to a panel if it will called. An additional widget and helper here is a icon tab bar which can call a panel or allows an easy panel moving by drag and drop. Based on docking side inside a QMainWindow the built-in layout manager switch between horizontal and vertical layout and arrange the panels in a new direction too.

## IndigoPanel
An IndigoPanel hold the content widgets. Furthermore it stores self properties, like size (in different orientations). Every panel has two drag areas, first one on top (titlebar) which allows to drag out and move the dock (based on custom drag event) and on bottom a resize handle to control the size inside a dock.