Go to the [releases page](https://github.com/beeradmoore/dlss-swapper/releases) and download the latest release.
The default and recommended way is to download and install `DLSS.Swapper-{version}-installer.exe`.

The other bundle types are providedd as alternatives to users who don't want to install applications, or have issues launching DLSS Swapper. 

### Bundle types

#### Installer

Installs onto your PC like a normal program. Downloaded DLLs are stored in local app data on your PC. Downside is if you uninstall DLSS Swapper you lose your downloaded DLLs.

#### Portable

This is a zip that you can extract and run from your Downloads folder, or move it to your desktop, or put it on a USB and use it on multiple PCs. It should not leave any data on that PC outside of its own folder. Useful if you can't install applications or want to take DLSS Swapper to multiple PCs with ease.

The downside is when there is a new version you have to move `StoredData` folder (and only this folder) from your old portable folder to your new one.

### Runtimes

In both cases you do not need to have .NET installed to run these applications.

#### net8 

This is using the older .NET 8 instead of the latest .NET 9. As of DLSS Swapper v1.1 we swapped to .NET 9, but as we did we also seen an increase in random crashes. If you have crashes on launch, please try this variant.

#### (the one not labelled as net8)

This is using the latest .NET 9 and should be the default unless you know your system has issues running it.
 
