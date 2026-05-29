# `DCUtils_wa`

|Attribute                    |Value                          |
|-----------------------------|-------------------------------|
|Name                         |`DCUtils_wa`                   |
|Description                  |\_Misc Custom Droste Components|
|Directive                    |                               |
|Location Within `/t/ESMP/D5/`|`Borland/Delphi5/CustomComp/`  |
|`{$R}` Directive             |`CheckCombo.dcr`, `DataPreviewDlg.dcr`, `ExtendedQuery.dcr`, `SQLExecutor.dcr`, `SQLParserU.dcr`, `dcASLMgr.dcr`, `dcCustItemPricing.dcr`, `dcLookupDlg.dcr`, `pbCosting.dcr`, `pbCosting2.dcr`, `pbItemDetails.dcr`, `pbItemDetails2.dcr`, `pbItemDetails_Generic.dcr`, `pbItemDetails_Generic2.dcr`, `pbUPCList.dcr`, `pbUPCList2.dcr`, `qrRRect.dcr`|
|Requires                     |[`dxEdtrD5`](../runtime/dxEdtrD5.md), `dxForumLibD5`, [`EQGridD5`](../runtime/EQGridD5.md), [`EQTLD5`](../runtime/EQTLD5.md), [`lmd50_d5`](../runtime/lmd50_d5.md), [`lmd50db_d5`](../runtime/lmd50db_d5.md), [`qrpt50`](../runtime/qrpt50.md), [`VclPD5P`](../runtime/VclPD5P.md)|
|Contains                     |`CheckCombo.pas`\*, `DC_Common.pas`\*\*, `DataPreviewDlg.pas`\*, `ExtendedQuery.pas`\*, `PBUPCList.pas`\*, `SQLExecutor.pas`\*, `SQLParserU.pas`\*, `dcASLMgr.pas`\*, `dcCustItemPricing.pas`\*, `dcCustomSQLExe.pas`\*, `dcCustomSQLExe2.pas`\*, `dcLookupDlg.pas`\*, `dcTblUtils.pas`\*, `fmDataPreviewDlg.pas`\*, `fmDataPreviewDlg.dfm`, `fmLookupDlg.pas`\*\*\*, `fmLookupDlg.dfm`, `pbCosting.pas`\*, `pbCosting2.pas`\*, `pbItemDetails.pas`\*, `pbItemDetails2.pas`\*, `pbItemDetails_Generic.pas`\*, `pbItemDetails_Generic2.pas`\*, `pbUPCList2.pas`\*, `qrRRect.pas`\*|
|Page                         |                               |

\* Exists in `CustomComp/pas/` not `CustomComp/`.

\*\*[`dc_Common`](../units/dc_Common.md) is used by multiple packages.

\*\*\* Exists in `CustomComp/` and `CustomComp/pas/`.  This wouldn't be a problem if the two copies were identical.  Unfortunately, they are not!  The copy in `CustomComp/` is bigger and newer so maybe it is the one for `DCUtils_wa`.  Also, the packages' contains clause does not specify a path so `CustomComp/` is where the compiler would look for `fmLookupDlg.pas`.  On the other hand, the timestamp on `fmLookupDlg.dcu` is after the copy in `CustomComp/pas/` but before the copy in `CustomComp/` so it likely came from the copy in `CustomComp/pas/`.  If the package was built with this `.dcu` then maybe the copy in `CustomComp/pas/` is the one for `DCUtils_wa`.  _Which one is correct?_

![Dependency Diagram](images/DCUtils_wa.png "Dependency Diagram")
