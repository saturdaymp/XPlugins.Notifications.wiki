# Local Workstation
To compile XPlugins.Notifications on you local Windows workstation you need to have [Visual Studio 2015](https://www.visualstudio.com/) along with [Xamarin](https://msdn.microsoft.com/en-us/library/mt613162.aspx).  You must also have access to a Mac with [Xamarin Studio](https://www.xamarin.com/studio) installed.

### Requirements
* [Windows 10](https://www.microsoft.com/en-ca/windows/get-windows-10)
  * Visual Studio 2015 (Update 3)
  * [Xamarin for Visual Studio 4.2 or higher](https://developer.xamarin.com/releases/vs/xamarin.vs_4/xamarin.vs_4.2/)
* Mac with [macOS Sierra](http://www.apple.com/ca/macos/sierra/)
  * [Xamarin Studio 6.1 or higher](https://developer.xamarin.com/releases/studio/xamarin.studio_6.1/xamarin.studio_6.1/)

Once you have all the requirements installed you should be able to clone this project and compile it.  If you run into any problem please let me know.

# TeamCity
XPlugins.Notifications uses TeamCity for continuous integration.  You can find the exact steps are how [Saturday MP](http://saturdaymp.com/) setup TeamCity [here](TeamCity-Setup).  You might have to adapt them for your own setup.

### Requirements
* TeamCity 10.0.2 or higher.
* Windows 10 with TeamCity build agent
  * Same requirements as local workstation above