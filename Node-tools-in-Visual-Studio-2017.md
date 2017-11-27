The current [guidance for setting up a developer workstation](https://docs.microsoft.com/en-us/sharepoint/dev/spfx/set-up-your-development-environment) calls for version 6.x of NodeJS. The Node Tools for Visual Studio (version 1.3.50201.08) is using NodeJS version 5.4.1.

Configure Visual Studio to use the NodeJS version you installed instead of the version included in the Visual Studio install:

- Click **Tools > Options**
- Expand **Projects and Solutions > Web Package Management**.
- Click on **External Web Tools**
- Select the entry **$(PATH)**.
- Click the up arrow to make this entry first in the list.

![](./images/ExternalWebTools.jpg)