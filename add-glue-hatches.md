# Add Glue Hatches

# TS\_ADDGLUEHATCHES

Add front / reverse hatch objects to selected polylines

&nbsp;

***

## Overview

This routine asks you to select some *Glue Boundaries* in the drawing and then it creates HATCH entities for each of the boundaries. A pop-up message is displayed at the end informing you how many HATCH entities were created for each layer.

### Filtering Criteria

It uses the following *filtering criteria* when selecting the Glue Boundaries:

&nbsp;

| **Filter Type** | **Value** |
| --- | --- |
| **Entity Type** | Closed LWPOLYLINE. |
| **Layer** | Glues\_Front Glues\_Reverse |


### Hatch Properties

The HATCH entities that are created have the following properties:

&nbsp;

| **Setting** | **Description** |
| --- | --- |
| **Layer** | The same layer as the LWPOLYLINE entity (colour BYLAYER). |
| **Elevation** | &#48;.0 |
| **Pattern** | Predefined pattern ANSI31. |
| **Pattern Angle** | This depends upon the *layer* of the HATCH entity. Glues\_Front: 0.0. Glues\_Reverse: 90.0 |
| **Scale** | &#50;.0 |


&nbsp;

![Notes icon](<lib/IconNote.png>)Each HATCH gets **associated** with the *Glue Boundary*.

&nbsp;

***

| [Previous Topic](<miscellaneous-ribbon-panel.md>) | [Next Topic](<create-new-viewport.md>) |
| --- | ---: |


