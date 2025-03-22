## Game does not have any DLLs
DLSS Swapper searches for DLLs with specific names. If they are not found 

TODO:


## Game is not in a ready to play state
Several things can cause to be in a not ready to play state such as:
- Game is a preload
- Game has a pending update
- Game is currently updating

When the game is in this state you can still change DLLs, however if there is an update pending it may override your changes. It is usually best to refresh the game and wait for this banner to disappear. 

## Imported manifest file could not be loaded

TODO 

## Imported DLL looks the same as a downloaded DLL

The way DLSS Swapper defines a "downloaded" and an "imported" DLL could also be called "known" and "unknown".

When you import a DLL we do a few checks to make sure it is not a duplicate of an existing DLL. One of those checks is to check against the known DLLs list. If the DLL is on the known list it will show up as though it was downloaded.

## My imported DLL disappeared

A side-effect of how DLSS Swapper handles "known" and "unknown" DLLs is if you import a DLL that is currently unknown it will show up in the app as an imported DLL. If DLSS Swapper later updates and this DLL is now known, that existing record will be converted from an imported state to a downloaded state.

See [imported DLL looks the same as a downloaded DLL](#imported-dll-looks-the-same-as-a-downloaded-dll
) for more information as to why we do this.