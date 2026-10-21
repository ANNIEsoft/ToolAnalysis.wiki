This is a list of code quality improvements that aren't necessarily bugs, but have been highlighted during code review and are considered high priority for improving quality of the code-base. 
|      Added On     |  Resolved by PR# | Affected ToolChains | Affected Tools |  Description | 
|-------------------|------------------|---------------------|----------------|--------------|
|     2026-10-21    |                  |        ???          | LAPPDTreeMaker | Files processed before merging #393 will crash any ToolChains using LAPPDTreeMaker, since the files will be missing the dual-ACDC maps. |
|     2026-10-21    |                  |        ???          | ProcessedLAPPDFilter | Files processed before merging #393 will crash any ToolChains using ProcessedLAPPDFilter because ... |