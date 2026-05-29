# `BusRulez`

|Attribute                    |Value                                                              |
|-----------------------------|-------------------------------------------------------------------|
|Name                         |`BusRulez`                                                         |
|Description                  |\_Artemik - Business Rules Validator for Droste                    |
|Directive                    |                                                                   |
|Location Within `/t/ESMP/D5/`|`Borland/Delphi5/CustomComp/`                                      |
|Requires                     |[`DCUtils_wa`](../unspecified/DCUtils_wa.md)                       |
|Contains\*                   |`dcBusRules.dcr`,`dcBusRules`, `fmBusRulesEditor`, `fmErrorHandler`|
|Page                         |                                                                   |

\*`BusRulez` looks for these four in `c:\program files\borland\delphi5\customcomp\` but this directory doesn't exist.  They do exist in `/t/ESMP/D5/Borland/Delphi5/CustomComp/`.  _Is it correct to assume these files are the missing files?_

---

Packages list the units they contain in their `contains` statement.  Units may use other units by listing them in their `uses` statements.  Even though a package may compile if all the used units are not listed in the `contains` statement it is good practice to list them all.  Unfortunately, `BusRulez` does not follow this practice.  What follows are the contained units and the units they use:

|Unit                      |`uses`                         |
|--------------------------|-------------------------------|
|`dcBusRules`              |`fmErrorHandler`, `br_Common`\*|
|`fmBusRulesEditor`        |`dcBusRules`, `dc_Common`\*\*  |
|`fmErrorHandler`\*\*\*    |`br_common`\*                  |
|`pas/fmErrorHandler`\*\*\*|`dc_common`\*\*                |

\*`br_Common.dcu` is in `/t/ESMP/D5/Borland/Delphi5/CustomComp/` but the `.pas` doesn't exist.  _Where is `br_Common.pas`?_

\*\*[`dc_Common`](../units/dc_Common.md) is used by multiple packages.

\*\*\*Earlier I said `fmErrorHandler` exists in `/t/ESMP/D5/Borland/Delphi5/CustomComp/`.  It also exists in `/t/ESMP/D5/Borland/Delphi5/CustomComp/pas/`.  This wouldn't be a problem if the two copies were identical.  Unfortunately, they are not!  They are different in only one way: one uses `br_common` while the other uses `dc_common`.  _Which one is correct?_
