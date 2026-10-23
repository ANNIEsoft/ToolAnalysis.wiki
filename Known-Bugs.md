This page lists known bugs awaiting resolution.
Also see [Outstanding Improvements](https://github.com/ANNIEsoft/ToolAnalysis/wiki/Oustanding-Improvements), which do not represent bugs but known improvements.

|      Added On     |  Resolved by PR# | Affected ToolChains | Affected Tools |  Description | 
|-------------------|------------------|---------------------|----------------|--------------|
|     2026-10-21    |                  | LAPPDProcessedAna, others ? | LAPPDTreeMaker | Files processed before merging [#393](https://github.com/ANNIEsoft/ToolAnalysis/pull/393) (dual-ACDC EBV2) have no ACDC 1 (`_1`) timing maps. `LAPPDLoadStore` maps their old keys onto `_0` only and leaves `_1` empty. `LAPPDTreeMaker` looks for the `_1` timing in every LAPPD event, can't find it, and throws an error each time. Recommended not to use on older data. Low priority.|
|     2026-10-21    |                  | LAPPDProcessedFilter| ProcessedLAPPDFilter | When run on files processed before [#393](https://github.com/ANNIEsoft/ToolAnalysis/pull/393) (dual-ACDC EBV2), the filter copies only the new `_0`/`_1` LAPPD timing keys. Old files don't have these, so the filtered file ends up with empty timing maps and the old timing keys are dropped. `LAPPDProcessedAna` and `BeamClusterAnalysis` then throw errors on that filtered file. Low prority since the old data already has filtered files. |
