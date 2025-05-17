# Draw Counters

# TS\_DRAWCOUNTERS

![Draw Counters Window](<lib/DrawCounters.png>)

The **Draw Counters** dialog allows you to configure parameters for placing counters in your drawing based on rule type and material thickness.

### Supported Entities

* Arcs
* Lines
* Polylines (including arc segments)

Note: The **Break at Intersections** option only applies to lines and linear segments of polylines.

### Settings

| Setting | Description |
| --- | --- |
| Material Thickness | Enter or select the material thickness. Used for calculating counter dimensions. |
| Rule | Choose the rule type for crease design: - 2pt – Standard rule height. - 3pt – Taller rule. |
| Counter Width | Manually enter or auto-calculate the counter width based on material thickness and rule. |
| Counter Offset | Manually define the distance of the counter from the crease rule. |
| Min. Crease Length | Minimum crease length for counter generation (default: 10.0 units). Shorter lines are ignored. |
| Break at Intersections | Detects intersections on crease entities (lines and linear polyline segments). Default is off. |


* **Material Thickness**\
Enter or select the material thickness. This value is used when calculating appropriate counter dimensions.
* **Rule**\
Choose the rule type to match the crease rule in your design:

  * **&#50;pt** – Standard rule height.
  * **&#51;pt** – Taller rule, used for specific materials or stronger creasing needs.

* **Counter Width**\
This defines the width of each counter. You can manually enter a value or use the **Calculate** button to automatically set it based on the selected material thickness and rule.
* **Counter Offset**\
This value defines the distance the counter is offset from the crease rule. It must be entered manually.
* **Min. Crease Length**\
The minimum length a crease must have to be considered for counter generation. Default value is **10.0** units. Shorter crease lines will be ignored.
* **Break at Intersections**\
When enabled, the counters will detect intersections on the crease entities and take them into account. Default value is off.

### Actions

* **OK**\
Applies the settings and generates the counters.
* **Note:** If counters already exist in the drawing, you will be prompted to delete them before proceeding. This prompt only appears if existing counters are detected.
* **Cancel**\
Closes the dialog without applying any changes.
