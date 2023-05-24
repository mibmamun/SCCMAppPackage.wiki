Welcome to the SCCMAppPackage wiki!

**SQLDeveloper-21.4**
Install: "InstallSQL.cmd"
Uninstall: "Remove.cmd"
Detection Method:
Setting Type: File System
Type: Folder
Path: C:\Oracle
File or Folder name: sqldeveloper-21.4.1.349.1822-x64


Install: 
Uninstall:
Detection Method:
Setting Type:
Type: 
Path: 
File or Folder name: 
**Tableau Desktop:**
Install: TableauDesktop-64bit-2021-3-3.exe /silent /norestart ACCEPTEULA=1 AUTOUPDATE=1 DESKTOPSHORTCUT=1
Uninstall: TableauDesktop-64bit-2021-3-3.exe /uninstall /silent
Detection Method:
Setting Type: File System
Type: Folder
Path: %ProgramFiles%\Tableau
File or Folder name: Tableau 2021.3

**Microsoft SQL Server Management Studio 18**
Install: "SSMS-Setup-ENU 18.10.exe" /install /quiet /norestart
Uninstall: "SSMS-Setup-ENU 18.10.exe" /iunistall /quiet /norestart
Uninstall start in: \\sccm-prd01\SCCMDeploymentPackage\Apps\Microsoft\Microsoft SQL Server Management Studio 18
Detection Method:
Setting Type:File System
Type: Folder
Path: %ProgramFiles(x86)%
File or Folder name: Microsoft SQL Server Management Studio 18