## Step 1 - Download the latest version of Qt
This [link](http://www.qt.io/download/) will take you through installing the latest version of Qt.

After installation you need to tell qtchooser where to find this install. Replace the two lines in the file below with the location to the bin (~/QT/5.6/gcc_64/bin) lib (~/QT/5.6/gcc_64/lib).

```
sudo gedit /usr/lib/x86_64-linux-gnu/qt-default/qtchooser/default.conf 
```

## Step 2 - Run ROS Qt Creator setup script.

### 2.1 - Setup for users  

  1. Save this [file](https://raw.githubusercontent.com/Levi-Armstrong/ros_qtc_plugins/master/setup.sh) in the location where everything should be loaded. Note: To save file, in browser go to File>Save page as...
  2. Next in a terminal, navigate to where the file was saved and execute the command below.  
     `$ bash setup.sh -u`

  Note: This process can be repeated to get the latest updates.

### 2.2 - Setup for developers  

  1. Clone your fork of the repository. Make sure to use the --recursive flag to get all submodules.
     `$ git clone --recursive -b master https://github.com/<user name>/ros_qtc_plugins.git`
  2. Next in a terminal, navigate into the repository directory and execute the command below.  
     `$ bash setup.sh -d`

 Note: Instruction 2 can can be repeated to get the latest updates for Qt Creator source. The developer must manually update there fork to get the latest version of ros_qtc_plugins.

## Step 3 - Testing Plugin.
   1. Execute the command below or launch using the desktop launcher.  
      `$ qtcreator`
   2. To verify that the plugin exist, goto File>New File or Project>Projects>Import Project>Import ROS Workspace. If the Import ROS Workspace is present then everything built correctly and is ready for development and testing.
