This is a list of code quality improvements that aren't necessarily bugs, but have been highlighted during code review and are considered high priority for improving quality of the code-base. 
For issues that could cause crashes or invalid output, please instead use [Known Bugs](https://github.com/ANNIEsoft/ToolAnalysis/wiki/Known-Bugs).

|      Added On     |  Resolved by PR# | Affected ToolChains | Affected Tools |  Description | 
|-------------------|------------------|---------------------|----------------|--------------|
|     2026-10-21    |                  |        All          |       Many     | Define Classes in DataModel directory to encapsulate groups of variables related to common features, providing features for resetting, populating and retreiving in ANNIEEvent, and setting variables attached to ROOT TTrees |
|     2026-10-21    |                  |        ???          | Many | Remove, update, or explicitly remark Tools and ToolChains that are no longer supported and incompatible with current event-building. |
|     2026-10-21    |                  | All          | LoadGeometry | Make Channel mapping run number dependent |

