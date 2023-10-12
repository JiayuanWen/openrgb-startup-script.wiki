## Installation
1. Download the sh file [here](https://github.com/JiayuanWen/openrgb-startup-script/releases/tag/v1.1-appimage)
2. Save it to a location of your choice
3. Make the script executable: \
```chmod +x /path/to/openRGB-login-appimage.sh``` 
4. Tell the script where your OpenRGB AppImage file is: \
 4.1. Run the script with `-l` flag follow by path of your OpenRGB AppImage file. \
   ```/path/to/openRGB-login-appimage.sh -l /path/to/OpenRGB.AppImage``` 

5. Refer to **Usage** below for additional settings. Once set, you can run the script without any flag to execute it. 

## Usage
#### Change which profile to load
Tell OpenRGB which RGB profile to load to your PC setup upon script execution.
* Run ```/path/to/openRGB-login-appimage.sh -p <profile name>```
* You can then run `/path/to/openRGB-login-appimage.sh` without any flag to execute the script.

#### Change whether to close OpenRGB after applying a profile
If set to true, OpenRGB will close itself after applying a profile, otherwise it will keep running in the background (You can see system tray icon).
* Run the script with -c flag:
  *   ```/path/to/openRGB-login-appimage.sh -c T``` to set closing OpenRGB to true
  *   ```/path/to/openRGB-login-appimage.sh -c F``` to set closing OpenRGB to false
* You can then run `/path/to/openRGB-login-appimage.sh` without any flag to execute the script.

## Execute on Startup
Set the script to execute on login. \
The steps depend on your desktop environment (Plasma, GNOME, Cinnamon, Mate...), so you will have to search it up how to setup login scripts for your DE. Just be sure the path to script is ```/path/to/openRGB-login-appimage.sh``` when asked.