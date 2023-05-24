Welcome to the SCCMAppPackage wiki!
Template:

**Notepad++**
Install: npp.8.5.3.Installer.x64.exe /S
Uninstall: "%ProgramFiles%\Notepad++\uninstall.exe" /S
Detection Method:
Setting Type: File System
Type: File
Path: %ProgramFiles%\Notepad++
File or Folder name: notepad++.exe
The file system setting must staisfy the following rile to indicate presence of this application:
Property: Date Modified
Operator: Equals
Value: 05/24/2022 11:35:00 AM

**GreenShot**
Install: Greenshot-INSTALLER-1.2.10.6-RELEASE.exe /VERYSILENT /NORESTART
Uninstall: call "C:\Program Files\Greenshot\unins000.exe" /VERYSILENT /NORESTART
Detection Method:
Setting Type: Folder
Type: File
Path: %ProgramFiles%
File or Folder name: Greenshot


**KeePass**
Install: KeePass-2.53.1-Setup.exe /verysilent /norestart
Uninstall: "%ProgramFiles%\KeePass Password Safe 2\unins000.exe" /VERYSILENT /NORESTART
Detection Method:
Setting Type: File System
Type: File
Path: %ProgramFiles%\KeePass Password Safe 2
File or Folder name: KeePass.exe

The file system setting must staisfy the following rile to indicate presence of this application:
Property: Date Modified
Operator: Equal
Value: 05/24/2022 11:35:00 AM

**Azure DevOps Integration Tool for Office**
Install: azuredevops_inttooloffice2019_enu.exe /S
Uninstall:
Detection Method:
Setting Type: File System
Type: Folder
Path: %ProgramFiles%\Common Files\microsoft shared
File or Folder name: Team Foundation Server



**Azure Storage Explorer**

Install:StorageExplorer-windows-ia32.exe /VERYSILENT /NORESTART /ALLUSERS
Detection Method:
Setting Type: File System
Type: file
Path: %ProgramFiles(x86)%\Microsoft Azure Storage Explorer
File or Folder name: StorageExplorer.exe

The file system setting must staisfy the following rile to indicate presence of this application:
Property: Date Modified
Operator: Equal
Value: 7/20/2021 11:11:12 PM

**SQLDeveloper-21.4**
Install: "InstallSQL.cmd"
Uninstall: "Remove.cmd"
Detection Method:
Setting Type: File System
Type: Folder
Path: C:\Oracle
File or Folder name: sqldeveloper-21.4.1.349.1822-x64

InstallSQL.cmd
RD /S /Q "C:\SXPDE\sqldeveloper_17.2.0.188-x64"
Remove.cmd
robocopy "\\ska-sccm-01\SCCMDeploymentPackage\Apps\Oracle\SQLDeveloper\17.2.0.188-x64 JDK 1.8.0\sqldeveloper_17.2.0.188-x64" C:\SXPDE\sqldeveloper_17.2.0.188-x64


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