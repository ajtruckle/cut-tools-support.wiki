# Revision History

## ![New Version Icon](<lib/IconNew.png>)Version 1.11.0.0 (Released: 16-05-2025)

* Updated the [TS\_DRAWCOUNTERS](<draw-counters>) routine to support arc entities and polyline arc segments.

## ![New Version Icon](<lib/IconNew.png>)Version 1.10.0.0 (Released: 15-04-2025)

* Implement [TS\_DRAWCOUNTERS](<draw-counters>) routine.

## ![New Version Icon](<lib/IconNew.png>)Version 1.10.0.0 (Released: 15-04-2025)

## ![New Version Icon](<lib/IconNew.png>)Version 1.9.0.2 (Released: 29-10-2024)

## ![New Version Icon](<lib/IconNew.png>)Version 1.9.0.0 (Released: 15-04-2024)

## ![New Version Icon](<lib/IconNew.png>)Version 1.8.0.1 (Released: 28-02-2024)

## ![New Version Icon](<lib/IconNew.png>)Version 1.8.0.0 (Released: 27-12-2023)

## ![New Version Icon](<lib/IconNew.png>)Version 1.7.2.4 (Released: 18-02-2022)

* Updated [Add Glue Hatches](<add-glue-hatches>) to support pre-selection set.
* Updated [Create New Viewport](<create-new-viewport>) to support pre-selection set.
* Updated [Draw Multiline](<draw-multiline>) to support pre-selection set.
* Updated [Draw Cut with multiple Gaps](<draw-cut-with-multiple-gaps>) to support pre-selection set.
* Updated [Draw Border](<draw-border>) to support pre-selection set.
* Updated [Draw Dimensions](<draw-dimensions>) to support pre-selection set.
* Updated [Draw Dimensions and Register Marks](<draw-dimensions-register-marks>) to support pre-selection set.
* Updated [Draw Registration Marks](<draw-registration-marks>) to support pre-selection set.
* Updated [Show Extents](<show-extents>) to support pre-selection set.
* Changed button text on [Save to DXF](<save-to-dxf>) window from **Save** to **Select**.

## ![New Version Icon](<lib/IconNew.png>)Version 1.7.2.3 (Released: 11-10-2021)

* Updated the menu / ribbon to consistently use **\^c\^c** before each command.
* Standardized all command id's used on the menu / ribbon.

## ![New Version Icon](<lib/IconNew.png>)Version 1.7.2.2 (Released: 10-10-2021)

* Initial support for Shareware Limitations. Most of the commands can now be *run a total of 30 times* or over a period of *30 days*. Whichever *occurs last*. Then you will need to purchase a license to continue using the software.

## ![New Version Icon](<lib/IconNew.png>)Version 1.7.2.1 (Released: 06-10-2021)

* The ribbon was not displaying some of the icons.
* Updated several help topics.

## ![New Version Icon](<lib/IconNew.png>)Version 1.7.2.0 (Released: 05-10-2021)

* Resolved an issue with the [Save to DXF](<save-to-dxf>) command where the initial view would not be set correctly in the new DXF file where it included rotated dimensions. This issue only affected BricsCAD.
* Initial support for Licensing (new commands [TS\_DISPLAYUID](<command-index#TS\_DISPLAYUID>) and [TS\_DISPLAYLICENSE](<command-index#TS\_DISPLAYLICENSE>)).
* Initial support for **BricsCAD V22**.

## ![New Version Icon](<lib/IconNew.png>)Version 1.7.1.0 (Released: 30-09-2021)

* The [Save to DXF](<save-to-dxf>) command now uses the respective CAD applications **File Save** dialog instead of the .Net Framework version.
* You can now specify the [DXF ASCII Version](<save-to-dxf#DXF\_ASCII\_VERSION>) on the **Save to DXF** dialog.
* Added [TS\_DISPLAYHELP](<command-index#TS\_DISPLAYHELP>) and [TS\_DISPLAYONLINEHELP](<command-index#TS\_DISPLAYONLINEHELP>) commands to the **Menu**.
* Added link to [Revision History](<https://www.trucklesoft.co.uk/cut-tools-help/revision-history.html> "target=\"\_blank\"") (online) to the **Installer**.

## ![New Version Icon](<lib/IconNew.png>)Version 1.7.0.0 (Released: 29-09-2021)

* Added **Help** button to several command dialogs.
* Added [TS\_DISPLAYHELP](<command-index#TS\_DISPLAYHELP>) and [TS\_DISPLAYONLINEHELP](<command-index#TS\_DISPLAYONLINEHELP>) commands.
* Updated help documentation.

## ![New Version Icon](<lib/IconNew.png>)Version 1.5.6.2 (Released: 21-09-2021)

* Initial implementation of the [Save to DXF](<save-to-dxf>) command.

## ![New Version Icon](<lib/IconNew.png>)Version 1.3.0.0 (Released: 25-01-2021)

* Initial implementation of the [Create New Viewport](<create-new-viewport>) command.

## ![New Version Icon](<lib/IconNew.png>)Version 1.2.9.0 (Released: 07-01-2021)

* Initial implementation of the [Draw Single Cut](<draw-single-cut>) command.

## ![New Version Icon](<lib/IconNew.png>)Version 1.2.8.0 (Released: 21-12-2020)

* Initial implementation of the [Draw Dimensions](<draw-dimensions>) command.
* Initial implementation of the [Draw Dimensions and Register Marks](<draw-dimensions-register-marks>) command.
* Initial implementation of the [Draw Registration Marks](<draw-registration-marks>) command.

## ![New Version Icon](<lib/IconNew.png>)Version 1.2.7.0 (Released: 02-10-2020)

* Initial implementation of the [Edit Materials](<edit-materials>) command.

## ![New Version Icon](<lib/IconNew.png>)Version 1.2.6.0 (Released: 15-05-2020)

* Adjusted the [Add Glue Hatches](<add-glue-hatches>) command to filter for *closed* LWPOLYLINE elements.

## ![New Version Icon](<lib/IconNew.png>)Version 1.2.5.0 (Released: 11-05-2020)

* Bug fixes to the [Add Glue Hatches](<add-glue-hatches>) command.

## ![New Version Icon](<lib/IconNew.png>)Version 1.2.4.0 (Released: 14-10-2019)

## ![New Version Icon](<lib/IconNew.png>)Version 1.2.3.0 (Released: 22-05-2019)

* Updated the [Show Extents](<show-extents>) command. It now ignores XLINE and RAY entities. Any other unsupported entity is indicated with a pop-up message.

## ![New Version Icon](<lib/IconNew.png>)Version 1.2.2.0 (Released: 18-05-2019)

* Cut-Tools now supports the **AutoCAD** platform.
* Cut-Tools now supports the **ZWCAD** platform.
* The command [Draw Multiline](<draw-multiline>) now supports both ARC and LINE entities **Draw Multiline (ARC)** is now obsolete.

## ![New Version Icon](<lib/IconNew.png>)Version 1.1.9.0 (Released: 09-05-2019)

* Initial implementation of the [About Cut-Tools](<about-cut-tools>) command which displays the latest version information and some handy hyperlinks to the website etc..

## ![New Version Icon](<lib/IconNew.png>)Version 1.1.8.0 (Released: 09-05-2019)

* Updates to the [Show Extents](<show-extents>) command (it now automatically *restarts* the command).
* Bug fixes to the [Draw Border](<draw-border>) command.

## ![New Version Icon](<lib/IconNew.png>)Version 1.0.9.0 (Released: 21-06-2017)

* Updates to the [Draw Border](<draw-border>)&nbsp; command (you can now specify the [width](<draw-border#NEW\_WIDTH>) and [height](<draw-border#NEW\_HEIGHT>) of the border and [Align to Bottom](<draw-border#BOTTOM>)).

## ![New Version Icon](<lib/IconNew.png>)Version 1.0.8.0 (Released: 06-04-2017)

* Initial implementation of the [Draw Border](<draw-border>) command.

## ![New Version Icon](<lib/IconNew.png>)Version 1.0.7.0 (Released: 12-04-2016)

* Initial implementation of the [Draw Cut with multiple Gaps](<draw-cut-with-multiple-gaps>) command.
* Implemented **Installer** for Cut-Tools.

## ![New Version Icon](<lib/IconNew.png>)Version 1.0.5.0 (Released: 18-03-2016)

* Initial implementation of the [Insert Material](<insert-material>) command.

## ![New Version Icon](<lib/IconNew.png>)Version 1.0.4.0 (Released: 15-12-2015)

* Initial implementation of the **Draw Multiline (ARC)** command.

## ![New Version Icon](<lib/IconNew.png>)Version 1.0.3.0 (Released: 13-10-2015)

* The [Draw Multiline](<draw-multiline>) command now supports multiple entities (*selection set*).

## ![New Version Icon](<lib/IconNew.png>)Version 1.0.2.0 (Released: 28-11-2014)

* Updated BricsCAD compatibility (version 15).

## ![New Version Icon](<lib/IconNew.png>)Version 1.0.1.0 (Released: 10-07-2014)

* The [Draw Multiline](<draw-multiline>) command now has a new setting [Make equal length at each end](<draw-multiline#MAKE\_EQUAL>).

## ![New Version Icon](<lib/IconNew.png>)Version 1.0.0.0 (Released: 17-06-2014)

* Initial implementation of [Draw Multiline](<draw-multiline>) command.
* This is the first release of Cut-Tools\!

