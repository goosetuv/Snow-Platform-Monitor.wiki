## Installation

The installation of **Snow Platform Monitor** is reasonably simple, this must be completed by a user that is Administrator on the desired installation machine. 

1. Download the [latest release](https://github.com/goosetuv/Snow-Platform-Monitor/releases/) of Snow Platform Monitor  
2. Unzip the .msi and run - you can change the installation path, however default is recommended
3. Once installed, open **SnowPlatformMonitor.Configurator.exe** as Administrator
4. Configure each tab, please note each tab is mandatory for configuration

Once the Configurator has been configured, you must create a Windows Scheduled Task to run the **SnowPlatformMonitor.Aggregator.exe** executable.  You can find tutorials online for this, however the SPM specific settings are:

### General
Ensure that **Run whether the user is logged on or not** is checked and that you are using an account with Administrator rights on the required servers.

### Actions
The action is **Start a program**, the **Program/Script** is the installation path of the Aggregator, for example **"C:\Program Files\Laim McKenzie\Snow Platform Monitor\SnowPlatformMonitor.Aggregator.exe"**, then under **Add arguments (optional)** add -run

## Updating

To update **Snow Platform Monitor**, much like installation this must be completed by a user that is an Administrator on the desired installation machine.

1. Download the [latest release](https://github.com/goosetuv/Snow-Platform-Monitor/releases/) of Snow Platform Monitor
2. Unzip the .msi and run
3. Open **SnowPlatformMonitor.Configurator.exe** and confirm on the **help** tab that it is the latest version

Due to the removal of the Service in v2.x, it has made updating easier.

## Update Route from v1.x.x

It is recommended to install v2.0 as a fresh install to ensure that all left over assets from v1.x.x are removed, however if you wish to install over the top, follow the below process.

- Open **SnowPlatformMonitor.Configurator.exe**
- Click on the **Service** tab and stop the SPM Service
- While on the **Service** tab, click Uninstall and uninstall the SPM Service from your machine
- Close the **SnowPlatformMonitor.Configurator.exe**
- Install v2.0 over the top of v1.x.x as you usually would with revisions of v1.x.x
- Go to C:\Program Files\Laim McKenzie\Snow Platform Monitor\ and delete
  - SnowPlatformMonitor.Service.exe
  - SnowPlatformMonitor.Service.exe.config