Make sure you have the latest version of [Visual Studio](https://www.visualstudio.com/downloads/) installed, and a [Git client](https://gitforwindows.org/).

Open your git client in the desired folder and enter:
`git clone --recursive "https://github.com/BreadFish64/pot8o-chip"`

Enter `./pot8o-chip/SDL/VisualC`and open SDL.sln in Visual Studio.

Retarget the projects if necessary.

Select the desired build configuration. (Debug/Release, select x64 as Win32 is not currently supported)

Select Build->Build Solution.
![](https://i.imgur.com/TQq6eJd.png)

Open pot8to-chip.sln.

Start local Windows debugger.