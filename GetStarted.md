# First-time Setup #

  1. **[Get latest](https://github.com/bkoopman/tridion-field-behavior-injection).**
  2. **Fix References**. Copy the DLLs mentioned in the `files.txt` to fix references from `%TRIDION\_HOME%\web\WebUI\WebRoot\bin` to the Resource folder.
    - `Tridion.Web.UI.Core.dll`
    - `Tridion.Web.UI.Editors.CME.dll`
    
    *The first two are optional on a CMS (they'll be in the GAC)*
  3. **Install extension using [the PowerShell Script](https://gist.github.com/rcurlette/7906029).**

# Create New Functionality #
  1. First decide if your tool fits into an existing `.ascx` control. Based on this do the following.
    1. Copy example and update/create new:

        2.1. Editor files    
        2.2. Model files

    2. Build (script copies DLLs and resource files. Update the `postbuild.bat` file as needed)
    3. Clear browser cache and open schema.


*Tip: with Chrome's console open, right-click on the refresh icon to clear browser cache and re-run a page.*