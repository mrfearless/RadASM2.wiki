# RadASM Custom Controls

Custom controls are dynamic link library files that add additional functionality to RadASM and to programs that make use of them. They can add new types of UI interaction that speeds up development for developers and potentially adds an ease of use quality to programs, for users that use them.

Custom controls can be added to RadASM in two ways: by using the menu `Option->Custom Controls` and browsing for the the appropriate dll file that hosts the controls or by manual editing the `RadASM.ini` file and adding the dll file reference to the `CustCtrl` section. Optionally the number of controls hosted in the dll file can be specified by manually editing the `CustCtrl` entry and appending a comma and the count of the number of controls. Below is an example of a `CustCtrl` entry:

```
[CustCtrl]
1=RACad.dll,1
2=RAEdit.dll,1
3=RAHexEd.dll,1
4=RAGrid.dll,1
5=SprSht.dll,1
6=WBDll.dll,1
7=RAFile.dll,1
8=RACodeComplete.dll,2
9=hl.dll,1
10=RAGraph.dll,1
11=RAVideo.dll,1
```

The **maximum** number of custom controls _was_ 32 and was raised to **64** with **v2.2.2.3** of RadASM.
A number of custom controls are already included with RadASM packages and these controls are stored in the same folder as RadASM.exe by default.

## Custom Control DLL

A custom control is a standard win32 dynamic link library file. The RadASM custom control dll requires at least two functions exported for it to be usable with RadASM (after it has been added to the CustCtrl section via manual entry or via menu option). These two functions are:
* `GetDef`
* `GetDefEx`

The prototypes for both functions are as follows:

```
GetDef    PROTO :DWORD ; nInx
GetDefEx  PROTO :DWORD ; nInx
```

If you are developing the custom control using assembly (and using RadASM) you will also need to specify in the definition file the required functions for exporting, for example:

```
LIBRARY MyControl
EXPORTS GetDef
        GetDefEx
```
### GetDef and GetDefEx functions
The `GetDef` function was used by earlier versions of RadASM v1.2.0.5 until RadASM v2.1.0.4 when the `GetDefEx` function was introduced to extend the functionality. `GetDef` remains to provide backward compatible support for older custom controls.

`GetDef` has one `DWORD` parameter, which is `nInx`, an index to the control hosted in the dll to fetch information for. `GetDef` must return in `eax` a valid pointer to a `CCDEF` structure for the specified index (`nInx` parameter) or `0` otherwise.

`GetDefEx` has one `DWORD` parameter, which is `nInx`, an index to the control hosted in the dll to fetch information for. `GetDefEx` must return in `eax` a valid pointer to a `CCDEFEX` structure for the specified index (`nInx` parameter) or `0` otherwise.

### CCDEF and CCDEFEX structures

```
;Used by RadASM 1.2.0.5
CCDEF          STRUCT
    ID         DD ? ; Controls uniqe ID
    lptooltip  DD ? ; Pointer to tooltip text
    hbmp       DD ? ; Handle of bitmap
    lpcaption  DD ? ; Pointer to default caption text
    lpname     DD ? ; Pointer to default id-name text
    lpclass    DD ? ; Pointer to class text
    style      DD ? ; Default style
    exstyle    DD ? ; Default ex-style
    flist1     DD ? ; Property listbox 1
    flist2     DD ? ; Property listbox 2
    disable    DD ? ; Disable controls child windows. 0=No, 1=Use method 1, 2=Use method 2
CCDEF          ENDS
```

```
;Used by RadASM 2.1.0.4+
CCDEFEX        STRUCT
    ID         DD ? ; Controls uniqe ID
    lptooltip  DD ? ; Pointer to tooltip text
    hbmp       DD ? ; Handle of bitmap
    lpcaption  DD ? ; Pointer to default caption text
    lpname     DD ? ; Pointer to default id-name text
    lpclass    DD ? ; Pointer to class text
    style      DD ? ; Default style
    exstyle    DD ? ; Default ex-style
    flist1     DD ? ; Property listbox 1
    flist2     DD ? ; Property listbox 2
    flist3     DD ? ; Property listbox 3
    flist4     DD ? ; Property listbox 4
    lpproperty DD ? ; Pointer to properties text to add
    lpmethod   DD ? ; Pointer to property methods
CCDEFEX        ENDS
```

Each field of the structures as pointed to by a defined .DATA variable should be filled in to help define how the control will work and respond. As example of a control using both structures could be like this:

```
.CONST
MYCTRLID       EQU 70000

.DATA
szTip          DB 'My New Control',0
szCap          DB 'Some Text to display',0
szName         DB 'IDC_MYCONTROL',0
szClass        DB 'MyControlClass',0
;                                                                                                        NILTWHCBCMMEVCSDAAMWMTLCSTFMCNAW   SFSTFSGIUSOSMHTxxIIBPOTTAWAATWDD
ccdef          CCDEF <MYCTRLID,offset szTip,0,offset szCap,offset szName,offset szClass,STYLE,EXSTYLE,   11111110000110000000000101000000b, 00010000000000011000000000000000b,0>
ccdefex        CCDEFEX <MYCTRLID,offset szTip,0,offset szCap,offset szName,offset szClass,STYLE,EXSTYLE, 11111110000110000000000101000000b, 00010000000000011000000000000000b,0,0,offset szProperty,offset Methods>
```

### CCDEF and CCDEFEX field details

Additional explanation and coverage of each field used in the `CCDEF` and `CCDEFEX` structures may help with understanding their purpose - using the example above.

**ID** (CCDEF/CCDEF) - this is a unique identifier for the custom control. Custom controls should use an value above 65535. In the example we are using a constant MYCTRLID with the value of 70000 to store in the `CCDEF` and `CCDEFEX` structures.

**lptooltip** (CCDEF/CCDEF) - a pointer to a string containing the tooltip to be displayed when the user hovers over the custom control's image button on the toolbox.

**hbmp** A handle to a bitmap used for the custom controls image button on the toolbox. Typically the bitmap is stored and compiled as a `BITMAP` resource in the custom control, and a call to LoadBitmap is used inside the `GetDef` and `GetDefEx` functions to obtain the handle and store it in the hbmp field before `GetDef` and `GetDefEx` returng the pointer to the CCDEF / CCDEFEX variable. Example: `Invoke LoadBitmap,hInstance,IDB_BMP`



