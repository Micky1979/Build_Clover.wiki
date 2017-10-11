## Info and limitations of the script

This script was originally created to be run in newer OSes like El Capitan, using Xcode 7.3+, but should work fine using gcc 4.9 (GCC49) in older ones. Also gcc 5.3 can be used but not actually advised.
 
Don't be surprised if this does not work in Snow Leopard (because can't).  
In Lion can require you to uncomment/comment some line in clover() function.

Using old Xcode like v7.2 and older, this script automatically disables LTO as suggested by the devs. The result will be binaries increased in size. Of course that is automatic only for standard compilations, but consider to switch back to gcc 4.9 (GCC49).  

UPDATE: actually using XCODE5 LTO is disabled anyway due to problems coming with Xcode 8 and new version of clang.  

Since v3.5 Build_Clover.command is able to build Clover in Ubuntu 16.04 +, using the built-in gcc and installing some dependecies like nasm, subversion, curl (wget is good if found) and the uuid-dev headers if not installed. Of course we're talking about only the amd64 release (x86_64).  
May work on new releases of Ubuntu as well, but not on older ones.  

UPDATE: since v4.0.9 this script is tested in Debian Jessie 8 using gcc 4.9.2, but be aware that usually Debian comes without sudo installed: in this case you have to manage to install it manually and enable your account as sudo user (or just install all dependencies manually).  

This script conform to Slice's will as the main Clover's developer: edk2 is actually set to the one, used by him and nasm should not be older than 2.12.02. Check for updates about Build_Clover.command because edk2 can be updated soon by Slice, or check for the logs on sourceforge and simply change the EDK2 revision variable inside the script by editing it to the advised one. Using the same revision that Slice use to build Clover ensure that we conform to Him, with the same identical conditions. If you are using different EDK2 revision and encounter problems of any kind, you should not complain for that!  

By default the script no longer build the iso image but if you need it, just edit BUILD_ISO="NO" to BUILD_ISO="YES" at the config file or enter the Developers mode. *(macOS only)  

You can build both 32/64 bit, only 32bit or only 64 bit packages!  

Enabling macros to build Clover EFI apply only to boot3/boot7, ia32 build can fail defining additional macros. In this case don't panic: use only 64-bit target or rebuild it with supported functionalities!  

"enter Developer mode" is an option designated for developers: no update, no downloads, no installations of any kind, just some options you can use to build Clover while you are editing the source code. May you encounter some errors with this mode (bad nasm version?), so you need to adjust all dependencies (by your-self) before run this way. Not a developer? Then don't use "Developer mode"!!!!  
 
Anyway the pkg and the iso image are generated in (and for) macOS X only.  

**Note about using the "R" mode of this script to create the src folder outside the Home folder:** blank spaces in the path are not allowed because it will auto-fail!