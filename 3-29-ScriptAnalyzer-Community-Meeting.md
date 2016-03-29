Agenda:

* Thank community for feedback/issues/suggestions. Also for PRs containing bug fixes and updated to help content

* Need Opinion: Identify Style based rules in default rule set
    - We need to consider adding certain Style based rules that have community consensus to the default rule set

* Need Opinion: Up for grab items:
    - How do we make progress on these? There are new rules/features suggested in the list.

* Feature asks: [Discuss scope/specifics]
  - Metadata management for Rules
    - Need a way of configuring rule behavior (Ex: cmdlet alias rule, deprecated cmdlet rule, shouldprocess)

  - Auto correction in ScriptAnalyzer
    - ScriptAnalyzer needs to emit suggested ‘extent’ for rule violations

  - SuppressMessage usage suggestion:
    - https://github.com/PowerShell/PSScriptAnalyzer/issues/459

* Go over issues page

* [Low Pri - FYI] ScriptAnalyzer v1.5 release content [4/1]:
  -   Perf optimization when handling Severity
  -   Updates to fix inconsistencies in severity emitted by rules (Get vs Invoke)
  -   Updates to PSCredential Usage error message and UserName and Password message
  -   Change image to WMF 5 for Appveyor
  -   New code review process using reviewable.io
  -   API layer  now accepts Profile input