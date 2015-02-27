#Getting started compiling XLE

The first few steps for compiling XLE are a little complicated. Engines are big, and there's a lot of surface-area to make compilation difficult. But here is a step-by-step process.

##Basic requirements (Windows)

XLE currently only includes project files for VS2010 (with Service Pack 1). 
However, the automatic upgrade to newer versions of Visual Studio should work.

For windows development, you should have the following installed:
- **Windows SDK 8.1** (search for Windows SDK on *MSDN.microsoft.com*)
 - this includes the latest DirectX headers
- **Java runtime** (https://java.com/download)
- **Microsoft Ribbon for WPF** (this is used to compile ribbons for GUI tools)
 - install from https://msdn.microsoft.com/en-us/library/ff799534.aspx

(You also need .Net 4.0. But that should be included with Visual Studio).

###Important note

Building in Visual Studio will execute a javascript script that will modify some of the .obj files. This is for recording build time and date. On some PCs it's possible that executing javascript will be disabled for security. That's ok, it just means that build date and some version information won't be available. 
To see the scripts, look in Solutions\BuildScripts.js.
Note that this script will execute "git describe" so it needs to be able to find a version of git.exe to execute.
I use javascript and the Windows Script Host for this because it's available on all Windows PCs without any extra dependencies (though obviously it's limited to Windows PCs)

##First Steps

Please set the following environment variables:

Variable | Value
----- | -----
**WINSDK_DIR** | The install directory for the Windows 8.1 SDK (default: *C:\Program Files (x86)\Windows Keys\8.1*). This is required so that XLE can find the include and header files for the SDK. See *x86.props* and *x64.props* for details about how this is referenced.
**XLE_DIR** |  Root XLE directory (eg, c:\XLE). This can be skipped if just compiling the samples for XLE. But game code that uses XLE won't sit in the same directory structure as XLE, so we need this define to find XLE header #included from game code.
**CLASSPATH** | Class path is used by Java to find java executables. You must add antlr jar to your class path *(it should be << xle dir >>\Foreign\Antlr-3.4\antlr-3.4-complete.jar)*

You must make sure that Visual Studio can find java.exe. 
- You can add java to your path
- or you can use the "Executable Directories" part of your Microsoft.Cpp.*.user.props

Java is used to execute Antlr, which is used for the shader parser. The Antlr execution actually happens during the compile process, so you'll get compile errors if CLASSPATH isn't set correctly.

Note that to actually change ribbon in the tools, you'll also need Windows SDK 7.1. Ahh, it's a hassle. But I've included the output .ribbon file in git so most people won't need that.

##Unzip foreign libraries

You must do the following manually:

1. Open the folder: **Foreign\OpenCOLLADA\COLLADASaxFrameworkLoader**
1. Unzip **CompressedLibFiles.7z** using 7-Zip (http://www.7-zip.org/)
1. Just use "Extract Here" -- this will create a new "lib" folder

The .lib files for this library are a little too big for Github (and anyway, it's just inconvenient if they are very large). There seems to be some problem in these .lib files, it's not clear why they are so big and wierd.

##Optional installs

XLE can link against the ambient occlusion dll from nVidia's Gameworks Visual FX. It's a quite good ambient occlusion implementation, and it's used in a number of high end games. 

In fact, nVidia's solution is so good, I haven't bothered to implement a separate AO implementation in XLE. I recommend grabbing the nvidia solution from here:
https://developer.nvidia.com/shadowworks.

Install to the folder:
- XLE\ForeignNonDist\GFSDK

You can enable it by setting the define **AO_IMPLEMENTATION** to **AO_IMPLEMENTATION_GFSDK** in *SceneEngine\AmbientOcclusion.cpp*

You may need to copy the .dll files to the XLE\Finals_* directories

##Starting compilation

Open **Solutions\Global.sln**. This is called "global.sln" because it contains all elements of XLE, including multiple start-up projects. XLE is split up into many smaller projects. In a game large project, the solution file may become too big to contain all of XLE as well as the game, so it's recommended to use multiple solution files for very big projects.


There is a **"HelloWorld"** sample. This is a good place to start. Look in the "Samples" folder of the solution.

If you've just got the latest version from git, there's a chance that there is a compile error in one of the configurations. In general, "Debug|Win32" should be the best reliable configuration.

##Copy d3dcompiler_47.dll

**d3dcompiler_47.dll** needs to be reachable for shader compilation. If the engine can't find this, no shaders will be compiled.

Normally, this means you will need to copy **d3dcompiler_47.dll** to the **Finals_Debug32** and **Finals_Profile32** directory. This dll is part of the DirectX redistributable (if you have the latest DirectX installed, just do a search in your Windows folder).

##Common errors

You may encounter one of the following errors while compiling for the first time.

Error | Solution
---- | -----
Cannot open include file: 'd3d11_1.h' | This header is part of DirectX11.1, which is distributed in Windows SDK 8.1. XLE needs some way to know where your Windows SDK is. You have 2 options. You can: <ul><li>set your **WINSDK_DIR** environment variable.</li><li>Or (if you know what you're doing), you can modify your Microsoft.Cpp.Win32.user.props & Microsoft.Cpp.x64.user.props files to point to the "shared" and "um" include and library folders in the sdk</li></ul> 
Errors from "tinythread.h" (like '\_\_asm' keyword not supported) | You might be compiling a x64 configuration. Try Win32.
warning msb3245: Could not resolve this reference. Could not locate the assembly "Microsoft.Windows.Shell" | You need to install Microsoft Ribbon For WPF. See  https://msdn.microsoft.com/en-us/library/ff799534.aspx
Failure during conversion to COFF: file invalid or corrupt | You may need to upgrade to Visual Studio 2010 Service Pack 1. Search on MSDN.
error MC3072: The property 'WindowChrome.IsHitTestVisibleInChrome' does not exist in XML namespace 'clr-namespace:Microsoft.Windows.Shell;assembly=Microsoft.Windows.Shell'. Line 307 Position 48. | The GUI tools are not compiling under VS2013 currently. There is a problem with the Microsoft's ribbon library. However, the rest of the engine should work.
After running, just get a lot of InvalidResource exceptions | Make sure you have d3dcompiler_47.dll in the same directory as your executable

##Dev team contact

The build process is complicated, so you may encounter problems.
If you can't compile, please contact the dev team at: xle@xlgames.com.

##Improvements required

Future improvements to make it a little easier
- [ ] find a way to use Antlr jar without changing CLASSPATH
- [ ] Upgrade to VS2012 natively.
- [ ] Setup precompiled headers for faster compiles
- [ ] The .net projects in the solution re-compile every time! This appears to be an issue in Visual Studio related to the resources within these projects. Hopefully it should be fixed with an upgrade to VS2012. If you're not using these projects, you can just remove them from the solution.
- [ ] better error messages when d3dcompiler_47.dll can't be found

