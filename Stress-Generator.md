The Stress Generator allows you to gauge the performance of your server by creating a variable number of of objects in an EngineeringModel.

The server must have an EngineeringModel on it that has the prefix "Stresser_" in the name in order to avoid destructive operations.

Operational Procedure:

1. Select the source data source type: CDP4 WebServices or OCDT WSP Server.
2. In case of CDP4 WebServices or OCDT WSP provide the server address by either typing one in or selecting one from the dropdown. Use the button next to the address box to store addresses for reuse. Once saved they become available in all server address interface dropdowns.
3. Provide valid credentials that correspond to a Person on the source with Site Administrator privileges.
4. Press the Login button. A successful login will be indicated by a green checkmark next to the button. 
6. Select the Engineering Model from the list on which you would like to perform the stress test.
7. Enter the parameters of the stress test:
   - The time interval: how long to pause in seconds between each operation.
   - Test object num: the number of objects to create
   - Element Name: the prefix to add to the name of Element Definitions to be created
   - Element Short Name: the prefix to add to the short name of Element Definitions to be created.
8. Put a checkmark next to "Delete all elements" to clean up the Engineering Model before the test.
9. Press "Start" to begin the test.
10. Once completed the Output window will indicate it.