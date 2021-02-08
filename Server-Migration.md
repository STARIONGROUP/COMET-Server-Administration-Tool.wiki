The server migration tool allows to move data from CDP4 servers, OCDT WSP servers and ECSS-E-TM-10-25 Annex C.3 compliant zip archives to a running instance of another CDP4 WebServices.

**Warning: Migrating servers is a potentially dangerous operation. The data on the target server will be entirely erased in the process, thus it is only recommended to migrate to fresh WebServises installations.**

Operational Procedure:

1. Select the source data source type: CDP4 WebServices, OCDT WSP Server or JSON (ECSS-E-TM-10-25 Annex C.3 compliant zip archive). If the latter is chosen, the file selection button will become enabled, which must be used to navigate to the archive.
2. In case of CDP4 WebServices or OCDT WSP provide the server address by either typing one in or selecting one from the dropdown. Use the button next to the address box to store addresses for reuse. Once saved they become available in all server address interface dropdowns.
3. Provide valid credentials that correspond to a Person on the source with Site Administrator privileges.
4. Press the Login button. A successful login will be indicated by a green checkmark next to the button. A list of Engineering Models on the source server will appear to the right of the login fields.
5. Select the Engineering Models you wish to migrate by placing a checkmark next to their name in the table. **Warning: Migration is potentially very lengthy operation and can take anywhere from a few minutes to a few hours depending on the size and number of models.**
6. Indicate whether you wish to supply a `migration.json` file with your transfer. This file allows to transfer user passwords between source and target servers. Currently only OCDT WSP 3.x can generate such transfer files. Please refer to their documentation. **If no file is provided the passwords of all users on the target server will be rest to "pass" and must be changed manually by the Site Administrator after the migration. Failing to do so constitutes a security risk!!**

If you are using a `migration.json` file to migrate from OCDT WSP you will need to refer to [OCDT Migration.json Post-Migration Actions](MigrationJsonActions).

7. Perform similar login operations for the target server. Only CDP4 WebServices type sources are supported.
8. Once successfully logged on the Migrate button will become enabled. Press it.
9. A model validation dialog will appear with a table of all errors found in the source models. Press "Attempt Fix" to try to fix them before migration. Failing to do so, may produce errors on the target server in the process.
10. Press Migrate to initiate the process.
11. The process will begin and the Migrate button will become inactive. Depending on size and number of models this can take a long time. The Output text will indicate success or failure at the bottom and the Migrate button will become active again when the process is done. Avoid doing anything else while this is happening.