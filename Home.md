<p align="center">
  <img width="460" height="300" src="https://github.com/parallel42/flow-documentation/blob/main/flow_logo.svg">
</p>

> **PARALLEL 42 WILL NOT PROVIDE SUPPORT FOR CUSTOM CONTENT.**  
> Additionally, Parallel 42 is not responsible for assisting, distributing, or maintaining custom scripts/widgets. This documentation will help find standard sim variables, but is not meant to teach you how to code. Create at your own risk.
<br/>

Flow is a menu replacement system for Microsoft Flight Simulator 2020. Not only does it offer better menus, it also enables Pro users to create their own scripts within the simulator.

Scripting in Flow is fairly straightforward. Flow's scripting engine taps into the sim's javascript confines to give you access to data and functions you normally wouldn't have access to outside of JS. We've built our own internal APIs to make it easy for anyone with basic knowledge of javascript to create scripts.

The User Agent of the sim's UI is:  
_"Mozilla/5.0 (Windows NT 6.2; Win64; x64) AppleWebKit/604.1.38 (KHTML, like Gecko) Chrome/49.0.2623 Safari/604.1.38 CoherentGT/2.0"_

To export and share your scripts, please go here: [Sharing scripts (Flow Pro)](https://github.com/parallel42/flow-documentation/wiki/2.-Sharing-scripts-(Flow-Pro))
<br/>
<br/>

## Keven's notes
While there is a code editor in sim, we **strongly recommend** using a full external code editor (like [Visual Studio Code](https://code.visualstudio.com/)) to write your code. You can use the Working Directory function at the bottom of the Script Editor's Settings page to automatically update your code from a folder on your PC. Alternatively, you can easily copy back-forth between the Flow script editor and your external code editor. 

MSFS has a tendency to reload panels at random times and might lead you to loose some unsaved changes if you create directly in the sim.

The Flow code editor will give you a console for basic debugging purposes. To debug your scripts in more detail, navigate to ``http://127.0.0.1:19999`` in your browser or use the **Coherent GT Debugger** executable that comes with the MSFS SDK (``SDK\Tools\CoherentGT Debugger\Debugger.exe``) and select **//42 Flow** from the list.