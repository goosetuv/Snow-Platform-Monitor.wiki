## Notice
This article is only applies to versions [1.x, 1.2, 1.3 and 1.4.x](https://github.com/goosetuv/Snow-Platform-Monitor/tags). For version documentation for version 2.x, please refer to [Installation and Updating v2.x](/goosetuv/snow-platform-monitor/wiki/Installation-and-Updating-v2.x).

## Installation

The installation of **Snow Platform Monitor** is reasonably simple, this must be completed by a user that is Administrator on the desired installation machine. 

1. Download the [latest release](https://github.com/goosetuv/Snow-Platform-Monitor/releases/) of Snow Platform Monitor  
2. Unzip the .msi and run - you can change the installation path, however default is recommended
3. Once installed, open **SnowPlatformMonitor.Configurator.exe** as Administrator
4. Configure each tab, please note each tab is mandatory for configuration
5. Once each tab is configured, click on **Service** and install and start the service

If the installation and configuration was successfully, you should be able to see the service running in Services on your machine along with the spm_svr_date.log file within the logs directory for today. 

If the log file is not visible, please confirm that the [permissions](https://github.com/goosetuv/Snow-Platform-Monitor/wiki/Permissions) are correct for the local service account, or, the account running the service. 

## Updating

To update **Snow Platform Monitor**, much like installation this must be completed by a user that is an Administrator on the desired installation machine.

1. Download the [latest release](https://github.com/goosetuv/Snow-Platform-Monitor/releases/) of Snow Platform Monitor
2. Open **SnowPlatformMonitor.Configurator.exe** as Administrator and stop the service, then close the Configuration GUI
3. Unzip the .msi and run
4. Reopen **SnowPlatformMonitor.Configurator.exe** and confirm on the **help** tab that it is the latest version
5. Restart the service