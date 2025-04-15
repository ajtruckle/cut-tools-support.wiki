# Create New Viewport

# TS\_NEWVP

Creates a new layout with 1:1 viewport for your selected entities

&nbsp;

***

## Overview

The command asks you to select some entities and these will become the basis for the new *paperspace layout.* Next, it calculates the *extents* for the selection set and adds a margin of 10.0 on all sides..

![Notes icon](<lib/IconNote.png>)The new layout is called **CutToolsLayout\[n\]** where *\[n\]* is the *number* of the layout.&nbsp;

### Viewport

The new viewport has the following properties:

&nbsp;

| **Setting** | **Description** |
| --- | --- |
| **Layer** | *Viewports* (colour 96) |
| **Locked** | Set to *True* |


### Plot Settings

The command will try to setup the *plot settings* automatically for you.

![Notes icon](<lib/IconNote.png>)The *printer configuration* **Print As PDF.pc3** needs to be in your device list.

&nbsp;

| **Setting** | **Description** |
| --- | --- |
| **Plot area** | Set to *Window* |
| **Center on page** | Set to *True* |
| **Drawing orientation** | Set to *Portrait* |
| **Printer Configuration Name** | *Print As PDF.pc3* (this should already be installed by the CAD software) |


![Notes icon](<lib/IconNote.png>)At the moment it is *impossible* to create a *custom paper size* in .PC3 files programmatically. This step will have to be done manually.

&nbsp;

***

| [Previous Topic](<add-glue-hatches.md>) | [Next Topic](<show-extents.md>) |
| --- | ---: |


