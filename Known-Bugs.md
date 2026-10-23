This page lists known bugs awaiting resolution.
Also see [Outstanding Improvements](https://github.com/ANNIEsoft/ToolAnalysis/wiki/Oustanding-Improvements), which do not represent bugs but known improvements.

|      Added On     |  Resolved by PR# | Affected ToolChains | Affected Tools |  Description | 
|-------------------|------------------|---------------------|----------------|--------------|
|     2026-10-21    |                  | LAPPDProcessedAna, others ? | LAPPDTreeMaker | Files processed before merging [#393](https://github.com/ANNIEsoft/ToolAnalysis/pull/393) (dual-ACDC EBV2) have no ACDC 1 (`_1`) timing maps. `LAPPDLoadStore` maps their old keys onto `_0` only and leaves `_1` empty. `LAPPDTreeMaker` looks for the `_1` timing in every LAPPD event, can't find it, and throws an error each time. Recommended not to use on older data. Low priority.|
|     2026-10-21    |                  |        ???          | ProcessedLAPPDFilter | Files processed before merging #393 will crash any ToolChains using ProcessedLAPPDFilter because ... |
