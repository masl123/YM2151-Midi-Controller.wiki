# Importing and Running the Project in Eclipse
1. Clone the repository into a new Folder. This Folder needs to be a subfolder of an eclipse workspace.
2. Open eclipse and select the path to the workspace
3. Right-click in the "Package-Explorer" and select "New --> Java-Project"
4. In the Dialog that opened, enter the name of the Folder you created in Step #1 and click on "Finish"
All the sources and libraries should be imported and can be viewed in the Project-Folder.
5. Run the Project. (At this Point the GUI should be displayed, but there may be exceptions because some externeral Files are not being found. That is OK. They will be found, when using the exported jar-File or when copying the files from the res-Folder into the bin-Folder of the Project).
6. If there are Unresolved compilation problems, the Java-Build-Path may not have been setup correctly by eclipse. Then you need to open the Project-Properties by right-clicking onto the Project-Folder and select the "Properties" option. In the Dialog that opens select "Java Build Path --> Libraries", and add all the jar-Files from the lib-Folder using the "Add JARs..." Button.


# Exporting the jar-File
The jar-Files for the Releases of this Project were built using eclipses export feature which can be used after running the Project once. It can be found by right clicking on the Project-Folder in eclipse and selecting "Export -> Java -> Runnable JAR file". On the next Page of the Dialog with the Title "Runnable JAR File Export":
- the corresponding "Launch configuration" of the Project has to be selected, 
- an empty Folder for the "export destination" needs to be set 
- and the option for "Library handling" needs to be set to "Copy required libraries into a sub-folder next to the generated JAR". 

When clicking on "Finish", a runnable jar-file will be created at the selected destination. 
To retrieve a fully functional Program, the Files from the res-Folder need to be copied into the Folder where the jar-File is located at. 







