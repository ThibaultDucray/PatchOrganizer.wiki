# Detailed User Guide

## Purpose

This software helps you organize "Hotone Ampero" and "Hotone Ampero One" patches from a PRST file you exported with the help of the Ampero Editor. It can only handle the complete exports, ie. files containing 99 patches.
<br/>It is build for MacOS.

## Open a file

You can't start from an empty document. Open an existing PRST file from the "Open" button, or from the "File" menu, and the patches will appear in the window.
<br/><img width="321" alt="image" src="https://user-images.githubusercontent.com/44524965/198902272-5cd37ddd-9d3a-439d-a9cf-21f04e3798c8.png">

## Viewing the patches

The list contains as many as your file contains user patches, which means 99 with today's Ampero firmwares.
<br/>Each patch is given in the same order than the one in your Ampero, from 1.1 to 33.3.
<br/><img width="311" alt="image" src="https://user-images.githubusercontent.com/44524965/198902341-10e76060-a253-4909-a848-316c57fb2c8d.png">

Patches you created with a User IR are marked with a filled cabinet icon.
<br/><img width="158" alt="image" src="https://user-images.githubusercontent.com/44524965/198902373-3f072cbe-aa39-41fb-af13-016dd376be7a.png">

Patches you created using factory IR are marked with an empty cabinet icon.
<br/><img width="158" alt="image" src="https://user-images.githubusercontent.com/44524965/198902393-fe838652-52d1-4af8-b5be-b0be9b1082bf.png">

## Reorder the patches

Use the mouse and/or keyboard to select the patches you want to move.
<br/>The Command and Shift keys help you select multiple patches, like in Finder.
<br/><img width="481" alt="image" src="https://user-images.githubusercontent.com/44524965/198902455-40c68611-5994-4fd9-a211-0b6d6c16a350.png">

Once selected, the patches can be drag-and-dropped anywhere you want in the list.
<br/><img width="481" alt="image" src="https://user-images.githubusercontent.com/44524965/198902483-86261492-76eb-4fca-98b6-a6d7a981d07e.png">

Since the file has not been saved and loaded again, the bank and patch number (ie. 1.1 ... 33.3) remain the same, to help you understanding what you moved.
<br/>If you're not happy with your modifications, you can reload the patches in their initial order with the "Reload" button or equivalent "File" menu entry.

## Renaming the patches - beta

You can rename the patches, by right-clicking or clicking again once it is selected, on the name. Remember names are 16 characters long. Don't worry if you provide a name too long, it will be truncated without any warning.
<br/><img width="331" alt="image" src="https://user-images.githubusercontent.com/44524965/198902661-2ecec775-4819-45c9-b3c5-70a800b55918.png">

This function is still beta, but it seems to work correctly.

## Saving the file

Use the "Save as" button, or the "File" menu entry, and chose a file name.
<br/> Your file is ready to be used by your Ampero. Import it in your Ampero with the help of the Ampero Editor.

## Troubles?

If the Ampero says the file is not valid, first try to toggle the "File" menu entry named "Tail bit" to the "Inverted" option. If it does not work better, set it back to "Normal" and please forget this option.
<br/><img width="462" alt="image" src="https://user-images.githubusercontent.com/44524965/198902860-50b23563-8c3b-4075-a925-00e721e7deb0.png">

Second, don't hesitate to send us the original and created files via the [Issues](https://github.com/ThibaultDucray/PatchOrganizer/issues) pages of this site, it will help us improve the software.
