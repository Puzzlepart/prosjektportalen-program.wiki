In order to upgrade the program installation, we recommend upgrading the project portal "core" as well.

The upgrade can be done using the following steps
1. Download the latest release packages of project portal (https://github.com/Puzzlepart/prosjektportalen/releases) and program (https://github.com/Puzzlepart/prosjektportalen-program/releases) and unzip them
2. Navigate to the unzipped program-folder and run the following PowerShell (update Url and Path to match your environment)
`.\Install.ps1 -Url "https://tenant.sharepoint.com" -ProjectPortalReleasePath "C:\releases\prosjektportalen-2.2.0.cdbcaa\" -Upgrade`