[<- Back to start](home)

# Setup
To use this tool, you can manually create your own workspace, or you could just drag & drop the [_install.wim and boot.wim_](#installwim-and-bootwim) files to the application directory.

### Manual workspace
You can do this by creating a folder wherever you want. I'd recommend the desktop to make it easy to find.  
In that folder (name it whatever you want!) you need to create 2 additional folders called [_mount_](#mount) and [_driver_](#driver). After this, paste in your [_install.wim and boot.wim_](#installwim-and-bootwim) files to the main directory of your workspace.

#### Mount
This folder is not to be modified and should remain empty to avoid any errors.

#### Driver
In this folder you need to paste the USB 3 driver you would like to install. The folder called _Drivers_ is the one that should be pasted in. So the path should be _workspaceFolder\driver\Drivers_.

### Install.wim and boot.wim
These two files are found inside the .ISO file of your operating system setup. They're located in the _sources_ folder inside that.