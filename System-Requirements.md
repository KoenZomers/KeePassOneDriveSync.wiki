## Windows

- The plugin is written for KeePass v2.45 but should work with any KeePass version in the 2.x range
- It requires to have the Microsoft .NET v4.5.2 framework installed. This means this plugin will NOT work on Windows XP as the Microsoft .NET Framework v4.5.2 is not available on that OS. On later operating systems, you may have to install or enable it manually.
- It only supports KeePass databases which are opened via File -> Open -> Open File in KeePass. Databases which you open via File -> Open -> Open URL will not be able to use this plugin and will get a message stating that they're not supported.
- It works with OneDrive Personal, OneDrive for Business on Office 365, TeamSites in SharePoint Online and SharePoint 2013, 2016 and 2019 on-premises as long as the SharePoint farm is configured to support Low Trust / ACS oAuth. High Trust oAuth is not supported yet.

## *nix through Mono

It has been reported that this plugin can work with KeePass on *nix environments as well. [See this message](https://github.com/KoenZomers/KeePassOneDriveSync/issues/35#issuecomment-649046239) for instructions.