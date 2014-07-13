## Ideal
1. Get link to your module (PSM1 or ZIP file)
2. Fork https://github.com/psget/psget/
3. Find Directory.xml, this is atom feed with all modules
4. Add or update your module (take any other module as example)
5. Test your added module using your local Directory.xml as the module source: 
`install-module mynewmodule -DirectoryUrl "file://${pwd}/Directory.xml"`.  
This assumes your current directory is your git checkout directory; otherwise replace `${pwd}` with the appropriate path.
6. Decide if some code need to be executed to complete installation or check if you have an `Install.ps1` which should no be executed for PsGet-installations. If one of the two is valid for you module, please read `How to execute arbitrary code after install?` below.
7. Commit and send me pull request.
8. In short time it will be available in main repo.

## Super Lazy
1. Create ticket in [Issues section](https://github.com/psget/psget/issues), put some information how to find your module
2. In some time it will be available in main repo

## FAQ

### How to package module?
If you have single PSM1 file, you are done. Nothing else is needed or required.
If your module is more then one script or have resources like images or even DLLs. Just ZIP module folder. PsGet is smart enough to find module within your ZIP file.

### Where to get link?
If you have single PSM1 file and you host it on GitHub, just give a raw link, something like https://raw.github.com/chaliy/psurl/master/PsUrl/PsUrl.psm1 .
If you want to distribute as ZIP and you host your code on GitHub, you can find ZIP button on your repository home page and copy link, something like http://github.com/psget/psget/zipball/master , this will be link to your ZIP file. Also you can find links to ZIP files for your tags.

### How to execute arbitrary code after install?
If nothing else is configurated in the Directory.xml PsGet check if next to your module file a file named `Install.ps1` exists and execute it automatically for installation and for update. If you don't want to execute the `Install.ps1` than you have to add the `DoNotPostInstall` to the xml like below. If you want to execute the `Install.ps1` or a other file only for installations and not for updates, you should add an invalid name as `PostUpdateHook` (best would be none). The file has to be a `*.ps1`-file. You can see a complex example below:

```
<entry>
    <id>HelloWorldWithoutPostInUp</id>
    <title type="text">HelloWorldWithoutPostInUp</title>
    <summary type="text">Zipped simple test module for PsGet.</summary>
    <updated>2011-05-01T15:52:10-07:00</updated>
    <author>
      <name>Florian Freudenberg</name>
    </author>    
    <content type="application/zip" src="https://github.com/psget/psget/raw/master/TestModules/HelloWorldWithPostInUp.zip" />
    <psget:properties>
      <psget:ModuleName>HelloWorld</psget:ModuleName>
      <psget:ProjectUrl>https://github.com/chaliy/psget/</psget:ProjectUrl> 
      <psget:NoPostInstallHook>[true/false]</psget:NoPostInstallHook> 
      <psget:PostInstallHook>[PostInstall.ps1/none]</psget:PostInstallHook>
      <psget:PostUpdateHook>[PostUpdate.ps1/none]</psget:PostUpdateHook>         
    </psget:properties>
  </entry>
``` 