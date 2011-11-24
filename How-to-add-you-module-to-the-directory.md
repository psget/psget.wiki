## Ideal
1. Get link to you module (PSM1 or ZIP file)
2. Fork https://github.com/chaliy/psget/
3. Find Directory.xml, this is atom feed with all modules
4. Add or update your module (take any other module as example)
5. Commit and send me pull request.
6. In short time it will be avaialble in main repo.

## Super Lazy
1. Create ticket in [Issues section](https://github.com/chaliy/psget/issues), put some information how to find your module
2. In some time it will be available in main repo

## FAQ

### How to package module?
If you have single PSM1 file, you are done. Nothing else is needed or required.
If your module is more then one script or have resources like images or even DLLs. Just ZIP module folder. PsGet is smart enough to find module within your ZIP file.

### Where to get link?
If you have single PSM1 file and you host it on GitHub, just give a raw link, something like https://raw.github.com/chaliy/psurl/master/PsUrl/PsUrl.psm1 .
If you want to distribute as ZIP and you host your code on GitHub, you can find 