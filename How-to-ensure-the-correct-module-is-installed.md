PsGet has a cmdlet called Get-PsGetModuleHash. It accepts the Path of the folder containing an installed module as a parameter and returns a single SHA-256 hash representing all the files in the module folder. For example:

    Get-PsGetModuleHash -Path $PSHOME\Modules\BitsTransfer

And the cmdlet return something like:

    1BF791F7481661BC11CB552F8F3C8ED3852EE21C026A75FFF2984CA4A5AA80B5

This value can then be used when calling the Install-Module cmdlet and you want to be sure you the exact same version of the module is installed without any changes or tampering:

    Install-Module -Module BitsTransfer -ModuleHash 1BF791F7481661BC11CB552F8F3C8ED3852EE21C026A75FFF2984CA4A5AA80B5

If the downloaded module's contents match the specified hash, it will be installed. Otherwise Install-Module will abort the installation and throw an error like this:

    Module contents do not match specified module hash. Ensure the expected hash is correct and the module source is trusted.

If a new version of a module is published its hash will change and any scripts specifying the hash will need to be updated. However, if you are running scripts in a security-conscious environment using the module hash feature will allow you to ensure only modules that you have decided to trust will be installed.