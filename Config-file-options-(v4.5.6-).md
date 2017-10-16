This page describes most settings that the users would use.

### XCODE
Overrides the XCODE profile, auto-detected by the script. For example, to force the XCODE5 profile on XCODE8 and later.  
Possible values: **XCODE32**, **XCODE5**, **XCODE8**  

### GNU
Override the GCC toolchain.  
Possible values: **GCC49**, **GCC53** (**GCC53** is used by default)

### Build_Tool
Determines the tool to build Clover - Xcode or GCC.  
Possible values: **XCODE**, **GNU**  
If anything else is set here, the script will exit with an error message.

### SUGGESTED_CLOVER_REV
Useful if you want to build specific Clover revision. If that option is set, you should option 1 or 2 in the menu to update the source to that version.

### MODE
Determines where the working folder should be created.  
Possible values: **S** (in ~/src), **R** (in the same folder where the script is located)  
Default value: **S**  

### BUILD_PKG
Determines the creation of Clover install package (macOS only).  
Possible value: **YES**, **NO**  
Default value: **YES**

### BUILD_ISO
Determines the creation of Clover ISO image.  
Possible value: **YES**, **NO**  
Default value: **NO**

### USEHFSPLUS
Determines if the proprietary HFS+ EFI driver will be included in the Clover package.  
Possible value: **YES**, **NO**  
Default value: **NO**

### USEAPFS
Determines if the proprietary APFS EFI driver will be included in the Clover package.  
Possible value: **YES**, **NO**  
Default value: **NO**

### USENTFS
Determines if the proprietary NTFS EFI driver will be included in the Clover package.  
Possible value: **YES**, **NO**  
Default value: **NO**

### DISABLE_CLEAR
Determines if the script should clear the screen at some point.  
Possible value: **YES**, **NO**  
Default value: **NO**

### GITHUB, CLOVER_REP, EDK2_REP
These settings contain the remote path to the script (for script updates) and the addresses of the Clover and EDK2 repos.