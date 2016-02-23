## Overview
The Model Component Properties comparator supports Earth System Model (ESM) inter-comparison.  It allows the user to view and compare information relating to the set of components that an ESM may use.  The user is guided through the process of selecting a set of models, components and properties.  Once the selection process is complete the user can view a comparison report in either HTML or CSV formats.  The CSV format is exportable to a spreadsheet for further analysis.  Help  information is available at all times by pressing the _**Help**_ button in the comparator toolbar.

Note - The comparator is a browser application designed to be used in conjunction with a mouse.  It is not designed for tablets and/or smart phones at this time.  The following browsers are supported : FireFox, Chrome, IE9+.

## Step 1 : Selecting Model Component Properties

Upon opening the comparator you are presented with a screen that guides you through the process of selecting models, components and properties.  Upon making a valid selection you can open the comparison report.

You are guided in the selection process by circular indicators that are displayed besides models and/or components.  When hovering over a model, an indicator is displayed besides each component that the model uses.  Conversely when hovering over a component, an indicator is displayed besides each model using the component in question.  When you have selected a set of models, further indicators besides the components are displayed so as to inform you which components are used by all models (intersection) or which components are used by all models (union).

Whereas the models are presented as a simple list, you will observe that both components and properties are presented as trees.  This reflects the fact that components and properties are organised in hierarchical structures, e.g. a component may have sub-components each of which may also have sub-components.  You may have to spend some time studying these hierarchies in order to grasp how the components and their associated properties are organised.

**N.B.**  All selected models, components & properties are highlighted so as to visually inform you of the selections you have made.

### Selecting Models
The set of available models are presented on the left hand side of the screen.  You navigate the models by simply scrolling up and down.  Besides each model in the list there is a _**View**_ button that opens up the ES-DOC viewer so as to allow you to view the available model documentation.

There are 3 ways to select a set of models for comparison:  
&nbsp;&nbsp;&nbsp;&nbsp;1.  Hover over a model and click, the model is now selected.  To unselect simply click again.  
&nbsp;&nbsp;&nbsp;&nbsp;2.  Check the _**Select All Models**_ checkbox (visible at the top of the model list), all models will now be selected.  Simply uncheck to unselect all models.  
&nbsp;&nbsp;&nbsp;&nbsp;3.  Hover over a component and double-click, all models that use that component are now selected.  

**N.B.**  When hovering over a model, an indicator is displayed besides each component that the model uses.   

### Selecting Components  
The set of available components are presented in the middle of the screen.  You navigate the tree by simply scrolling up and down.  You select a component by simply clicking.  Upon selection of a component the set of associated properties are displayed.  

Each component with at least one selected property is styled accordingly.  The current component (i.e. the last component clicked) is also styled accordingly.  

**N.B.**  When hovering over a component, an indicator is displayed besides each model using the component in question.  

### Selecting Properties  
The set of associated properties are presented as a tree to the right of the screen.  _The visible properties are filtered by the currently selected component._  You navigate the tree by simply scrolling up and down.  

There are 2 ways to select a set of properties for comparison:  
&nbsp;&nbsp;&nbsp;&nbsp;1.  Hover over a property and click, the property is now selected.  To unselect simply click again.  If the property has child properties then it's children are also selected / unselected.  
&nbsp;&nbsp;&nbsp;&nbsp;2.  Check the _**Select All Properties**_ checkbox (visible at the top of the property tree), all properties will now be selected.  Simply uncheck to unselect all properties.  

### Opening the report
When you have made a valid set of selections the _**Next**_ button is enabled in the comparator toolbar.  Pressing this button opens the report.  

### Resetting selections
When you have made a valid set of selections the _**Reset**_ button is enabled in the comparator toolbar.  Pressing this button resets your selections and the screen returns to the state when you first opened the comparator.  

## Step 2 : Viewing the comparison report

As noted above, the comparison report is accessed by pressing the _**Next**_ button which is enabled when a valid selection has been made.  The report itself is essentially a 2-D matrix: along the X-axis are the set of selected components and their properties; along the Y-axis are the set of selected models.  

The report cells are populated with the component property values for the model in question.  If a model does not use a component then **#** is displayed in the report cell, i.e. indicating **out of scope**.  If a model has missing component property documentation then **???** is displayed in the report cell, i.e. indicating **incomplete**.


### Switching Formats  
The report can be viewed in either HTML or CSV (comma-separated values) formats.  You switch formats by pressing either the _**HTML**_ or _**CSV**_ buttons in the comparator toolbar.  

### HTML Format  
The report is initially displayed in HTML format as a simple table.  If the size of the generated table is too big then horizontal and vertical scroll bars are displayed to allow you to navigate through the report.  

### CSV Format  
When the report is displayed in CSV format you can export the report to a spreadsheet by performing the following:  
&nbsp;&nbsp;&nbsp;&nbsp;1. Create a file with the .csv extension somewhere upon on your local file system.  
&nbsp;&nbsp;&nbsp;&nbsp;2. Copy the report CSV to the clipboard.  
&nbsp;&nbsp;&nbsp;&nbsp;3. Paste the report CSV into the .csv file.  
&nbsp;&nbsp;&nbsp;&nbsp;4. Open the .csv file from a spreadsheet application such as Microsoft Word or Open Office.  
&nbsp;&nbsp;&nbsp;&nbsp;5. Format the spreadsheet accordingly.  