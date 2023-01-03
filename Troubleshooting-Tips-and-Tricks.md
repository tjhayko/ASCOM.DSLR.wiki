If you are running into errors using Sharpcap 3.3 or lower, we strongly recommend trying the Sharpcap 4.0 beta (or higher).  Sharpcap was originally designed for cameras without a mechanical shutter, and the 4.0 beta is much more DSLR friendly!


# Canon 
## EOS Ra (and maybe other R series)
One user has reported that their EOS Ra didn't work when plugged directly into a USB 3 port, but did work when plugged into a USB2 hub plugged into the same USB 3 port.

# Nikon
## Issues on Windows 11
It has been reported that the installation doesn't work correctly on Windows 11.
## .NET version issues
Ensure that all possible .NET versions are installed.  It looks like the Nikon SDK uses some mix of versions that may not be installed on various versions of Windows.  Not the greatest solution, we know, but we don't have camera or time to test all of these (sorry!).
## NINA reports md3 files corrupt or in use
At least one user has reported this issue, and fixed it by installed the Microsoft Visual C++ 2010, 2013, 2015 and 2017 redistributables. Again, not the greatest solution (sorry again!).

# Turning on Logging
In the event that you get errors testing or using the driver, try the following:
1. Ensure that you camera is able to access bulb mode.  Setting your camera to manual mode usually does this.
2. Turn off Autofocus (this can be on your attached lens, or in the camera settings)
3. Ensure that you have the ASCOM Platform installed.

If these steps don't help, set the drop down value in the properties window for "Camera Log Level" to "Trace", rerun whatever is failing.  Logs will be generated under the folder "Documents\ASCOM\Logs YYYY-MM-DD\" (YYYY = current year, MM = current month, DD = Current date).  Save these logs, and get in touch with the developers who can review the logs (and hopefully fix whatever problem you are having!).

# Regional Settings
If you have issues taking exposures please make sure your regional settings are:
![](https://i.ibb.co/zfpN1v3/image.png)

and looks like the example.