# ATT&CK Sync

- [ATT\&CK Sync](#attck-sync)
  - [Questions and Feedback](#questions-and-feedback)
  - [Guidance](#guidance)
    - [Proposing Changes](#proposing-changes)
    - [Updating Dependencies](#updating-dependencies)
  - [How Do I Contribute?](#how-do-i-contribute)

Many organizations and cyber defenders, including the [Center for Threat-Informed Defense](https://ctid.mitre-engenuity.org/) (Center), build projects that depend in some way on MITRE ATT&CK®. Some projects map security control frameworks to ATT&CK techniques while others consume ATT&CK data for search and display purposes. These projects typically depend on a specific release of ATT&CK – generally whatever version of ATT&CK was current at the time that the project was being developed. The ATT&CK team has a semiannual release cadence and, as new versions of ATT&CK come out, these projects fall behind and become out-of-date. The ATT&CK team publishes release notes and a script for comparing two versions of ATT&CK, which are a helpful start for consuming ATT&CK upgrades, but leave some room for further efficiencies. This led the Center to consider: how can existing projects be migrated from older versions of ATT&CK to the latest version, and how can this be done in an efficient manner? 

The ATT&CK Sync project has been developed to help address these challenges in order to perform the ATT&CK version migration process more efficiently. The ATT&CK Sync project provides tools and a methodology that organizations can use to implement their own solutions for consuming ATT&CK upgrades and upgrade their existing projects to maintain currency with the latest version of ATT&CK, saving time and effort. By staying up to date on ATT&CK releases, organizations around the world can keep their threat-informed defense timely and relevant to emerging threats.

The ATT&CK Sync resources are applicable to potentially any project that depends on ATT&CK:
* ATT&CK Sync Diff Tool: A tool that parses ATT&CK releases and produces a machine-readable changelog of the output.
* ATT&CK Sync Website: Interface allowing users to easily view differences between two versions of ATT&CK.
* Methodology: A written methodology for using ATT&CK Sync to migrate projects that depend on ATT&CK to an updated version.

While the ATT&CK Sync project is focused on assisting any organization to update their existing projects that incorporate ATT&CK data sources to newer versions of ATT&CK, projects may have unique needs. There may be a need to customize the way the changelog is used, and custom code may need to be written to process the changelog. To help meet these needs for customization, the underlying code of the ATT&CK Sync Diff Tool is also available. 

To ground the needs in and applicability to a real-world project, the Center applied the tool and methodology to its existing NIST SP 800-53 mapping repository. Therefore, updated NIST 800-53 mappings (Rev 4 and Rev 5) for ATT&CK v12.1 have also been published.

## Questions and Feedback

Please submit issues for any technical questions/concerns or contact ctid@mitre-engenuity.org directly for more general inquiries.

Also see the guidance for contributors if are you interested in contributing or simply reporting issues.

## Guidance

### Proposing Changes

- Please open a [Pull Request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests) (PR) against the `main` branch for any desired changes. The PR will be reviewed by the project team.
- Note that all PR checks must pass to be eligible for merge approval.

## How Do I Contribute?

We welcome your feedback and contributions to help advance ATT&CK Sync. Please see the guidance for
contributors if are you interested in [contributing or simply reporting issues.](https://github.com/center-for-threat-informed-defense/attack-sync/blob/main/CONTRIBUTING.md)

Please submit [issues](https://github.com/center-for-threat-informed-defense/attack-sync/issues) for any
technical questions/concerns or contact ctid@mitre-engenuity.org directly for more general inquiries.
