Welcome to the SCCMAppPackage wiki!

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
Uninstall start in: \\ska-sccm-01\SCCMDeploymentPackage\Apps\Microsoft\Microsoft SQL Server Management Studio 18
Detection Method:
Setting Type:File System
Type: Folder
Path: %ProgramFiles(x86)%
File or Folder name: Microsoft SQL Server Management Studio 18