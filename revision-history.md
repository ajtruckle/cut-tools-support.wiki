# Revision History

### ![New Version Icon](<lib/IconNew.png>)Version 1.7.2.4 (Released: 18-02-2022)

* &nbsp;
  * Updated [Add Glue Hatches](<add-glue-hatches.md>) to support pre-selection set.
  * Updated [Create New Viewport](<create-new-viewport.md>) to support pre-selection set.
  * Updated [Draw Multiline](<draw-multiline.md>) to support pre-selection set.
  * Updated [Draw Cut with multiple Gaps](<draw-cut-with-multiple-gaps.md>) to support pre-selection set.
  * Updated [Draw Border](<draw-border.md>) to support pre-selection set.
  * Updated [Draw Dimensions](<draw-dimensions.md>) to support pre-selection set.
  * Updated [Draw Dimensions and Register Marks](<draw-dimensions-register-marks.md>) to support pre-selection set.
  * Updated [Draw Registration Marks](<draw-registration-marks.md>) to support pre-selection set.
  * Updated [Show Extents](<show-extents.md>) to support pre-selection set.
  * Changed button text on [Save to DXF](<save-to-dxf.md>) window from **Save** to **Select**.

***

### ![New Version Icon](<lib/IconNew.png>)Version 1.7.2.3 (Released: 11-10-2021)

* &nbsp;
  * Updated the menu / ribbon to consistently use **\^c\^c** before each command.
  * Standardized all command id's used on the menu / ribbon.

***

### ![New Version Icon](<lib/IconNew.png>)Version 1.7.2.2 (Released: 10-10-2021)

* &nbsp;
  * Initial support for [Shareware Limitations](<shareware-limitations.md>). Most of the commands can now be *run a total of 30 times* or over a period of *30 days*. Whichever *occurs last*. Then you will need to purchase a [license](<licensing.md>) to continue using the software.

***

### ![New Version Icon](<lib/IconNew.png>)Version 1.7.2.1 (Released: 06-10-2021)

* &nbsp;
  * The ribbon was not displaying some of the icons.
  * Updated several help topics.

***

### ![New Version Icon](<lib/IconNew.png>)Version 1.7.2.0 (Released: 05-10-2021)

* &nbsp;
  * Resolved an issue with the [Save to DXF](<save-to-dxf.md>) command where the initial view would not be set correctly in the new DXF file where it included rotated dimensions. This issue only affected BricsCAD.
  * Initial support for [Licensing](<licensing.md>) (new commands [TS\_DISPLAYUID](<command-index.md#TS\_DISPLAYUID>) and [TS\_DISPLAYLICENSE](<command-index.md#TS\_DISPLAYLICENSE>)).
  * Initial support for **BricsCAD V22**.

***

### ![New Version Icon](<lib/IconNew.png>)Version 1.7.1.0 (Released: 30-09-2021)

* &nbsp;
  * The [Save to DXF](<save-to-dxf.md>) command now uses the respective CAD applications **File Save** dialog instead of the .Net Framework version.
  * You can now specify the [DXF ASCII Version](<save-to-dxf.md#DXF\_ASCII\_VERSION>) on the **Save to DXF** dialog.
  * Added [TS\_DISPLAYHELP](<command-index.md#TS\_DISPLAYHELP>) and [TS\_DISPLAYONLINEHELP](<command-index.md#TS\_DISPLAYONLINEHELP>) commands to the **Menu**.
  * Added link to [Revision History](<https://www.trucklesoft.co.uk/cut-tools-help/revision-history.html> "target=\"\_blank\"") (online) to the **Installer**.

***

### ![New Version Icon](<lib/IconNew.png>)Version 1.7.0.0 (Released: 29-09-2021)

* &nbsp;
  * Added **Help** button to several command dialogs.
  * Added [TS\_DISPLAYHELP](<command-index.md#TS\_DISPLAYHELP>) and [TS\_DISPLAYONLINEHELP](<command-index.md#TS\_DISPLAYONLINEHELP>) commands.
  * Updated help documentation.

***

### ![New Version Icon](<lib/IconNew.png>)Version 1.5.6.2 (Released: 21-09-2021)

* &nbsp;
  * Initial implementation of the [Save to DXF](<save-to-dxf.md>) command.

***

### ![New Version Icon](<lib/IconNew.png>)Version 1.3.0.0 (Released: 25-01-2021)

* &nbsp;
  * Initial implementation of the [Create New Viewport](<create-new-viewport.md>) command.

***

### ![New Version Icon](<lib/IconNew.png>)Version 1.2.9.0 (Released: 07-01-2021)

* &nbsp;
  * Initial implementation of the [Draw Single Cut](<draw-single-cut.md>) command.

***

### ![New Version Icon](<lib/IconNew.png>)Version 1.2.8.0 (Released: 21-12-2020)

* &nbsp;
  * Initial implementation of the [Draw Dimensions](<draw-dimensions.md>) command.
  * Initial implementation of the [Draw Dimensions and Register Marks](<draw-dimensions-register-marks.md>) command.
  * Initial implementation of the [Draw Registration Marks](<draw-registration-marks.md>) command.

***

### ![New Version Icon](<lib/IconNew.png>)Version 1.2.7.0 (Released: 02-10-2020)

* &nbsp;
  * Initial implementation of the [Edit Materials](<edit-materials.md>) command.

***

### ![New Version Icon](<lib/IconNew.png>)Version 1.2.6.0 (Released: 15-05-2020)

* &nbsp;
  * Adjusted the [Add Glue Hatches](<add-glue-hatches.md>) command to filter for *closed* LWPOLYLINE elements.

***

### ![New Version Icon](<lib/IconNew.png>)Version 1.2.5.0 (Released: 11-05-2020)

* &nbsp;
  * Bug fixes to the [Add Glue Hatches](<add-glue-hatches.md>) command.

***

### ![New Version Icon](<lib/IconNew.png>)Version 1.2.4.0 (Released: 14-10-2019)

***

### ![New Version Icon](<lib/IconNew.png>)Version 1.2.3.0 (Released: 22-05-2019)

* &nbsp;
  * ### Updated the [Show Extents](<show-extents.md>) command. It now ignores XLINE and RAY entities. Any other unsupported entity is indicated with a pop-up message.

***

### ![New Version Icon](<lib/IconNew.png>)Version 1.2.2.0 (Released: 18-05-2019)

* &nbsp;
  * Cut-Tools now supports the **AutoCAD** platform.
  * Cut-Tools now supports the **ZWCAD** platform.
  * The command [Draw Multiline](<draw-multiline.md>) now supports both ARC and LINE entities **Draw Multiline (ARC)** is now obsolete.

***

### ![New Version Icon](<lib/IconNew.png>)Version 1.1.9.0 (Released: 09-05-2019)

* &nbsp;
  * Initial implementation of the [About Cut-Tools](<about-cut-tools.md>) command which displays the latest version information and some handy hyperlinks to the website etc..

***

### ![New Version Icon](<lib/IconNew.png>)Version 1.1.8.0 (Released: 09-05-2019)

* &nbsp;
  * Updates to the [Show Extents](<show-extents.md>) command (it now automatically *restarts* the command).
  * Bug fixes to the [Draw Border](<draw-border.md>) command.

***

### ![New Version Icon](<lib/IconNew.png>)Version 1.0.9.0 (Released: 21-06-2017)

* &nbsp;
  * Updates to the [Draw Border](<draw-border.md>)&nbsp; command (you can now specify the [width](<draw-border.md#NEW\_WIDTH>) and [height](<draw-border.md#NEW\_HEIGHT>) of the border and [Align to Bottom](<draw-border.md#BOTTOM>)).

***

### ![New Version Icon](<lib/IconNew.png>)Version 1.0.8.0 (Released: 06-04-2017)

* &nbsp;
  * Initial implementation of the [Draw Border](<draw-border.md>) command.

***

### ![New Version Icon](<lib/IconNew.png>)Version 1.0.7.0 (Released: 12-04-2016)

* &nbsp;
  * Initial implementation of the [Draw Cut with multiple Gaps](<draw-cut-with-multiple-gaps.md>) command.
  * Implemented **Installer** for Cut-Tools.

***

### ![New Version Icon](<lib/IconNew.png>)Version 1.0.5.0 (Released: 18-03-2016)

* &nbsp;
  * Initial implementation of the [Insert Material](<insert-material.md>) command.

***

### ![New Version Icon](<lib/IconNew.png>)Version 1.0.4.0 (Released: 15-12-2015)

* &nbsp;
  * Initial implementation of the **Draw Multiline (ARC)** command.

***

### ![New Version Icon](<lib/IconNew.png>)Version 1.0.3.0 (Released: 13-10-2015)

* &nbsp;
  * The [Draw Multiline](<draw-multiline.md>) command now supports multiple entities (*selection set*).

***

### ![New Version Icon](<lib/IconNew.png>)Version 1.0.2.0 (Released: 28-11-2014)

* &nbsp;
  * Updated BricsCAD compatibility (version 15).

***

### ![New Version Icon](<lib/IconNew.png>)Version 1.0.1.0 (Released: 10-07-2014)

* &nbsp;
  * The [Draw Multiline](<draw-multiline.md>) command now has a new setting [Make equal length at each end](<draw-multiline.md#MAKE\_EQUAL>).

***

### ![New Version Icon](<lib/IconNew.png>)Version 1.0.0.0 (Released: 17-06-2014)

* &nbsp;
  * Initial implementation of [Draw Multiline](<draw-multiline.md>) command.
  * This is the first release of Cut-Tools\!

