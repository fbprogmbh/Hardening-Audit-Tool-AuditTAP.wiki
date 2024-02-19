We offer several ways of how you can use our free of charge . 
Find several detailed explanations below and use them as follows:

* Installation via PSGallery - just install our package directly from PowerShell Gallery.
* Manual installation - use the manual way in case you do not have internet connectivity on the system you want to check. We are aware of these "non connected" scenarios for example in datacenter environments.
* Use our installer to install or update

### Installation from PS Gallery
Simple and straight-forward. Install  with a single line of code.
```PowerShell
Install-Module -Name ATAPAuditor
```

### Video tutorial for manual installation
Following the well-known phrase "A picture is worth a thousand words" we visualized -installation in a roughly three minute video.
The first half of the video guides through the process of manual installation, the second half shows installation via PowerShell Gallery.

<div align="center">
   <a href="https://www.youtube-nocookie.com/embed/5fJGdHCxqpM">
     <img src="https://img.youtube.com/vi/5fJGdHCxqpM/0.jpg" 
      alt="How to get a transparent system hardening report?" 
     >
   </a>
</div>

See the [Installing a PowerShell module](https://docs.microsoft.com/en-us/PowerShell/scripting/developer/module/installing-a-PowerShell-module) guide for more specific instructions.

1. Download the most [recent release](https://github.com/fbprogmbh/Audit-Test-Automation/releases/latest)
2. In case your systems security configuration prevents direct execution / access on internet based ("untrusted") files you may need to "unblock" the file first. 

```PowerShell
Unblock-File -Path .\Audit-Test-Automation-5.8.zip -Verbose
```
The following screenshot shows the output:

![grafik](https://user-images.githubusercontent.com/35689334/208451043-e183cb31-629c-493c-a46b-97d14c002e70.png)

3. Extract the archive, for example by using the following commands in PowerShell or by using your favourite unzipping toolset.  
When using PowerShell, please check correct version number with below code example.

```PowerShell
Expand-Archive -Path ".\Audit-Test-Automation-5.8.zip" -DestinationPath "AuditTAP"
```
4. Copy `ATAPAuditor` and `ATAPHtmlReport` modules to any of the paths of `$env:PSModulePath`.


### Installer

Download the installer from the [releases](https://github.com/fbprogmbh/Audit-Test-Automation/releases) page. The wizard will guide you through the installation steps to install the necessary modules, along with a convenient Start-menu shortcut.

### Linux
For usage on Linux systems a PowerShell installation is required. The necessary steps depend on the Linux distribution and is documented [here](https://docs.microsoft.com/en-us/PowerShell/scripting/install/installing-PowerShell-on-linux). Once PowerShell is installed proceed with a [manual](#manual-installation) installation or using [PS Gallery](#installation-from-ps-gallery).