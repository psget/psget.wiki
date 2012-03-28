This page attempts to describe the sources of PowerShell modules that PsGet supports in a manner similar to how the [Node Package Manager documentation describes a package](http://npmjs.org/doc/developers.html#What-is-a-package).

A module is:

a) A `<ModuleName>.psm1` file  
b) A zip file containing files including at least one of a `<ModuleName>.psd1` file, or (a), or `<ModuleName>.dll` file  
c) A url that resolves to (a) or (b)  
d) a `<ModuleName>` that is published in the PsGet directory with (c)  