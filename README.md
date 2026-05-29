# Used Designtime Packages

Eplus "Project Options" dialog box "Packages" tab list these designtime packages.  All must be selected for 1) the project to compile and/or 2) all forms/datamodules can be opened and rendered in the IDE.

Packages with missing source code are indicated with asterisks (\* or \*\*).

|Name                                                                             |Path From `T:\ESMP\D5\`                                                      |?|
|---------------------------------------------------------------------------------|-----------------------------------------------------------------------------|-|
|[\_Business Rules Validator for Droste](designtime/BusRulez.md)\*                |`borland\delphi5\CustomComp\BusRulez.bpl`                                    |y|
|[\_Custom Droste ADS utilities](unknown/dcADSUtils.md)\*\*                       |`borland\delphi5\CustomComp\dcADSUtils.bpl`                                  |y|
|[Advantage TDataSet Descendant Components](designtime/adsd50d.md)                |`borland\delphi5\Projects\Bpl\adsd50d.bpl`                                   |y|
|Borland ADO DB Components                                                        |`borland\delphi5\Bin\dclado50.bpl`                                           | |
|Borland BDE DB Components                                                        |`borland\delphi5\Bin\dclbde50.bpl`                                           | |
|Borland Database Components                                                      |`Borland\Delphi5\Bin\dcldb50.bpl`                                            | |
|Borland Internet Components                                                      |`borland\delphi5\Bin\dclnet50.bpl`                                           | |
|Borland InternetExpress Components                                               |`borland\delphi5\Bin\dclwbm50.bpl`                                           | |
|Borland Sample Automation Server Components                                      |`borland\delphi5\Bin\dclaxserver50.bpl`                                      | |
|Borland Sample Components                                                        |`borland\delphi5\Bin\dclsmp50.bpl`                                           | |
|Borland Standard Components                                                      |`borland\delphi5\Bin\dclstd50.bpl`                                           | |
|Borland Web Wizard Package                                                       |`borland\delphi5\Bin\DBWEBXPRT.BPL`                                          | |
|Delphi 1.0 Compatibility Components                                              |`borland\delphi5\Bin\dcl31w50.bpl`                                           | |
|devSoft Inc. IP\*Works!&nbsp;&nbsp;&nbsp;&nbsp;www.dev-soft.com                  |`borland\delphi5\Bin\ipworks4.bpl`                                           | |
|EurekaLog                                                                        |`C:\Program Files (x86)\EurekaLog 6\Delphi5\ExceptionExpert5.bpl`            | |
|[ExpressMemData by Developer Express Inc.](designtime/dcldxmdsD5.md)             |`Developer Express Inc\ExpressMemData\Delphi 5\Lib\dcldxmdsD5.bpl`           |y|
|[ExpressQuantumTreeList by Developer Express Inc.](designtime/dclEQTLD5.md)      |`Developer Express Inc\ExpressQuantumGrid\Delphi 5\Lib\dclEQTLD5.bpl`        |y|
|[Gnostice QuickReport Export](designtime/DCLgtQRD50Pro.md)                       |`borland\delphi5\quickrpt\PsQRFilters 2.1\QRExport3\Lib\D5\DCLgtQRD50Pro.bpl`|y|
|Internet Explorer Components                                                     |`borland\delphi5\Bin\dclie50.bpl`                                            | |
|[LMD-Tools 5.0 Components](designtime/dcllmd_D5.md)                              |`borland\delphi5\Projects\Bpl\dcllmd_D5.bpl`                                 |y|
[Misc Controls and Components](unknown/MISC30_D5.md)\*\*                          |`projects\dcsys\MISC30_D5.bpl`                                               |y|
|[QuickReport Components](designtime/dclqrt50.md)                                 |`borland\delphi5\Bin\dclqrt50.bpl`                                           |y|
|[t:\esmp\d5\borland\delphi5\CustomComp\dcCommon2.bpl](unspecified/dcCommon2.md)\*|`borland\delphi5\CustomComp\dcCommon2.bpl`                                   |y|
|[t:\esmp\d5\borland\delphi5\Projects\Bpl\dcado.bpl](unknown/dcado.md)\*\*        |`borland\delphi5\Projects\Bpl\dcado.bpl`                                     |y|
|[TeeChart 5.0 for QuickReport Components Design Package](unknown/dcltqr50.md)\*\*|`borland\delphi5\Bin\dcltqr50.bpl`                                           |y|
|[Toolbar97](unspecified/tb9750.md)\*                                             |`borland\delphi5\Projects\Bpl\tb9750.bpl`                                    |y|
|[TurboPower LockBox 2.07 Design-time package - VCL50](designtime/L207_d50.md)    |`lockbox\source\L207_d50.bpl`                                                |y|
|[TurboPower LockBox 2.07 Run-time package - VCL50](unspecified/L207_r50.md)      |`borland\delphi5\Projects\Bpl\L207_r50.bpl`                                  |y|

\* Has missing source code.

\*\* All source code is missing.

---

These packages are not listed on the "Project Options" dialog box "Packages" tab.  They are, however, still used by Eplus but indirectly &mdash; not directly.  They are present in the above packages' `required` statement.

|Name                                       |Path From `t/ESMP/D5/`                                      |Required By                              |?|
|-------------------------------------------|------------------------------------------------------------|-----------------------------------------|-|
|[`DCUtils_wa`](unspecified/DCUtils_wa.md)\*|`Borland/Delphi5/CustomComp/`                               |\_Business Rules Validator for Droste    |y|
|[`gtQRD50Pro`](runtime/gtQRD50Pro.md)\*    |`Borland/Delphi5/quickrpt/PsQRFilters 2.1/QRExport3/Source/`| Advantage TDataSet Descendant Components|y|

\* Has missing source code.
