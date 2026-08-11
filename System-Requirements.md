## Windows

- The plugin is written for KeePass v2.45 but should work with any KeePass version in the 2.x range
- It requires to have the Microsoft .NET v4.8 framework installed. This means this plugin will NOT work on Windows XP as the Microsoft .NET Framework v4.8 is not available on that OS. On later operating systems, you may have to install or enable it manually.
- It only supports KeePass databases which are opened via File -> Open -> Open File in KeePass. Databases which you open via File -> Open -> Open URL will not be able to use this plugin and will get a message stating that they're not supported.
- It works with OneDrive Personal, OneDrive for Business on Microsoft 365, sites in SharePoint Online and SharePoint 2013, 2016, 2019 and SPSE on-premises. For OneDrive Personal, OneDrive for Business and SharePoint Online, the Microsoft Authentication Library (MSAL) will be used to authenticate through your browser. For SharePoint On-premises, the SharePoint farm needs to be configured to support Low Trust / ACS oAuth. High Trust oAuth is not supported.

## *nix through Mono

It has been reported that this plugin can work with KeePass on *nix environments as well. [See this message](https://github.com/KoenZomers/KeePassOneDriveSync/issues/35#issuecomment-649046239) for instructions.