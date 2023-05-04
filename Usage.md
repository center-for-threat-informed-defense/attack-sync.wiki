Many organizations and cyber defenders, including the Center for Threat-Informed Defense (Center), build projects that depend in some way on MITRE ATT&CK®. Some projects map security control frameworks to ATT&CK techniques (e.g., the NIST SP 800-53 mappings) while others consume ATT&CK data for search and display purposes (e.g., Attack Flow and ATT&CK Powered Suit). These projects typically depend on a specific release of ATT&CK – generally whatever version of ATT&CK was current at the time that the project was being developed. The ATT&CK team typically releases new versions of ATT&CK twice per year and, as new versions of ATT&CK come out, these projects fall behind and become out-of-date. ATT&CK Sync has been developed to provide users of ATT&CK data with an efficient way to maintain currency of existing projects with releases of ATT&CK, keeping their threat-informed defense timely and relevant to emerging threats.

**ATT&CK Sync Website User Guide**

The [ATT&CK Sync website](https://center-for-threat-informed-defense.github.io/attack-sync/) allows users to easily access the deltas that they care about between two versions of ATT&CK. The resultant output assists with easily identifying changes between two versions of ATT&CK which is a valuable resource for migrating projects that depend on ATT&CK to the most recent or a newer version. 

From the home page, users are presented with a simple form. The following information is input to generate all changes between two versions of ATT&CK:
1. Old Version - Select original version, i.e., the version of ATT&CK currently in use by the project.
2. New Version - Select updated version, i.e., the version of ATT&CK to which to migrate.
3. Domain - Select ATT&CK product, i.e., Enterprise, ICS, or Mobile.
4. See Changes - Click this button to see the differences or delta between the selected original and updated versions.

![Example - ATT CK_Sync - ICS](https://user-images.githubusercontent.com/4438591/236341123-886f98b1-daf9-4b92-a6af-9857857313b6.png)


The user is then brought to differences summary displays which are detailed changelogs showing the deltas as a list of changes that can be collapsed or expanded, and highlights text that has been added, changed, or removed.

![ICS_changelog](https://user-images.githubusercontent.com/4438591/236341175-63ed2b75-25e4-4ac9-a46b-eec7d4d21732.png)


**User Story**

I have a set of cybersecurity controls mapped to ATT&CK for Enterprise vX. I would like to update them to map to a newer version of ATT&CK, vY.

1. I visit ATT&CK Sync HTML page. 
2. I select ATT&CK version used for my existing mappings as well as the ATT&CK version to which I would like to update (e.g., old=X, new=Y), select Enterprise from the dropdown, and click "See Changes". 
3. I am returned with output display of detailed diffs for Mitigation, Technique, Sub-technique, etc. changes between existing and update ATT&CK versions (e.g., ATT&CK vX to ATT&CK vY changes) associated with my existing mappings. 
4. I am able to use the output ATT&CK delta information and custom tooling to link with my mappings. Items of interest to me include:
   a. New Mitigations, Techniques, and Sub-techniques (ID and Name)
   b. Deprecated Mitigations, Techniques, and Sub-techniques (ID and Name)
   c. Changed Mitigations, Techniques, and Sub-techniques (ID and Name)
      i. Changed fields, old and new
      ii. Specific changes to descriptions, highlighted green/red in the output
