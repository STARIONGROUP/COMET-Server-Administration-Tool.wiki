The syncer tool allows to move SiteReferenceDataLibrary and DomainOfExpertise data from CDP4 servers, OCDT WSP servers and ECSS-E-TM-10-25 Annex C.3 compliant zip archives to a running instance of another CDP4 WebServices. This is a non-destructive operation and will not damage existing data on the target server

Operational Procedure:

1. Select the source data source type: CDP4 WebServices, OCDT WSP Server or JSON (ECSS-E-TM-10-25 Annex C.3 compliant zip archive). If the latter is chosen, the file selection button will become enabled, which must be used to navigate to the archive.
2. In case of CDP4 WebServices or OCDT WSP provide the server address by either typing one in or selecting one from the dropdown. Use the button next to the address box to store addresses for reuse. Once saved they become available in all server address interface dropdowns.
3. Provide valid credentials that correspond to a Person on the source with Site Administrator privileges.
4. Press the Login button. A successful login will be indicated by a green checkmark next to the button. 
5. Select either Site Reference Data Library or Domain of Expertise from the ClassKind field depending on the data you would like to sync. A list of objects of the selected type on the source server will appear to the right of the login fields.
6. Select the objects you wish to sync by placing a checkmark next to their name in the table. Chained RDLs will also sync their dependencies.
7. Perform similar login operations for the target server. Only CDP4 WebServices type sources are supported.
8. Once successfully logged on the Sync button will become enabled. Press it.
10. Press Sync to initiate the process.
11. The process will begin and the Sync button will become inactive. Depending on size and number of objects this can take a long time. The Output text will indicate success or failure at the bottom and the Migrate button will become active again when the process is done. Avoid doing anything else while this is happening.