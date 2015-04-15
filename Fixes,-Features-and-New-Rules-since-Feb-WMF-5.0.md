We have made numerous additions and updates since releasing PowerShell ScriptAnalyzer as part of [February Windows Management Framework 5.0](http://blogs.msdn.com/b/powershell/archive/2015/02/24/powershell-script-analyzer-static-code-analysis-for-windows-powershell-scripts-amp-modules.aspx) release.

## Features:
* "Recursive" switch to analyze a folderpath in Invoke-ScriptAnalyzer
* Three levels of Severity - Error/Warning/Informational
* Robust Engine that does emits non-terminating errors (Ex: for failed ast parse) and continues rule application when running on multiple scripts


## Rules:
* DSC Rules for resources - Parameter validation, Usage of standard DSC functions, return type validation, support for DSC classes
* Detecting the usage of positional parameters as opposed to using named parameters
* Detect DSC configuration/resource files and disable default rule checkings on DSC configuration and resource files.

## Fixes:
* Better heuristics to detect usage of Username and Password instead of PSCredential type
* Better accuracy in the detection of uninitialized variables
* Better error messages, added error line numbers and file names
* Identifying usage of PSBound parameters and PowerShell supplied variables such as $MyInvocation
* Fixed terminating errors including "Illegal characters in Path"

