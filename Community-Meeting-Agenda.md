# May 24, 2016

- Thank the community
- Brief overview of the next release
    - Engine
        - Add a `SaveDSCResourceDependency` switch to allow `Invoke-ScriptAnalyzer` to download a DSC Resource module from PSGallery in the event of a `ModuleNotFoundDuringParse` parse error.
        - Add `SuggestedCorrections` property to `DiagnosticRecord`
            - This property emits text that can rectify the violation which triggered the rule
            - The primary purpose of this feature is to enable quick-fix scenarios in editors (vscode)     
        - Add `Name` as a positional parameter in `Get-ScriptAnalyzerRule`
        - Add `Remove` verb to `UseShouldProcessForStateChangingFunctions` rule
        - Add a `ScriptPath` property to DiagnosticRecord that returns the full path of the script
        - Fix the parsing of `Settings` parameter value when a hashtable is given
        - Fix writing error record while running rule suppression
        - Fix rule suppression in DSC Configuration definitions

    - Rules
        - Add suggested correction feature to the following rules:
            - `PSAvoidUsingCmdletAliases`
            - `PSAvoidUsingPlainTextForPassword`
            - `PSMisleadingBacktick`
            - `PSUseToExportFieldsInManifest`
            - `PSMissingModuleManifestField`
        - Fix extents of: 
            - `UseSingularNoun`
            - `UseApprovedVerb`
            - `AvoidUsernameAndPasswordParams`

- Discuss the following issues:
    - SaveDscResourceModule switch name (PR [#534](https://github.com/PowerShell/PSScriptAnalyzer/pull/534), issue [#520](https://github.com/PowerShell/PSScriptAnalyzer/issues/520))
        - Should it be ‘SaveModuleDependency’ to future proof it?
    - Settings file precedence [#518](https://github.com/PowerShell/PSScriptAnalyzer/issues/)
    - PSShouldProcess false positives [#521](https://github.com/PowerShell/PSScriptAnalyzer/issues/521)
        - Related Issues [#194](https://github.com/PowerShell/PSScriptAnalyzer/issues/194), [#283](https://github.com/PowerShell/PSScriptAnalyzer/issues/283)
    - Rule sets [#383](https://github.com/PowerShell/PSScriptAnalyzer/issues/383)
    - Binary Modules [#447](https://github.com/PowerShell/PSScriptAnalyzer/issues/447)