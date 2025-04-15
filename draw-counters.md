# Draw Counters

# TS\_DRAWCOUNTERS

![Draw Counters Window](<lib/DrawCounters.png>)

Use the **Draw Counters** dialog to specify parameters for generating counter shapes based on selected rules and material thickness.

### Settings

* **Material Thickness**\
Select the thickness of the material from the dropdown. This value is used in conjunction with the rule type to calculate counter dimensions
* **Rule**\
Choose the rule type:

  * **&#50;pt** – Standard rule height for most jobs.
  * **&#51;pt** – Taller rule used in heavy-duty or specialty applications.

* **Counter Width / Offset**\
These fields define the width and offset of the counters. You can either enter them manually or use the **Calculate** button to automatically compute values based on the material and rule selection.
* **Min. Crease Length**\
Specifies the minimum length of a crease for which a counter should be drawn. Counters will not be generated for crease lines shorter than this value.

### Actions

**OK**\
Applies the settings and generates the counters.

> **Note:** If counters already exist in the drawing, you will be prompted to delete them before proceeding. This prompt only appears if existing counters are detected.

**Cancel**\
Closes the dialog without applying any changes.
