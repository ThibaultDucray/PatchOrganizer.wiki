# Detailed User Guide

## Purpose

This software helps you organize "Hotone Ampero" and "Hotone Ampero One" patches from a PRST file you exported with the help of the Ampero Editor. It can only handle the complete exports, ie. files containing 99 patches.
<br/>It is built for MacOS and Windows. The screenshots below are taken from the Mac version, but only few differences exist between both versions.

![patchorganizer104](https://user-images.githubusercontent.com/44524965/200187448-b357577c-f382-4f9a-b82a-5d06fc073da9.jpg)

## Opening a file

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

## Reordering the patches

Use the mouse and/or keyboard to select the patches you want to move.
<br/>The Command / Control and Shift keys help you select multiple patches, like in Finder/ Explorer.
<br/><img width="481" alt="image" src="https://user-images.githubusercontent.com/44524965/198902455-40c68611-5994-4fd9-a211-0b6d6c16a350.png">

Once selected, the patches can be drag-and-dropped anywhere you want in the list.
<br/><img width="481" alt="image" src="https://user-images.githubusercontent.com/44524965/198902483-86261492-76eb-4fca-98b6-a6d7a981d07e.png">

Since the file has not been saved and loaded again, the bank and patch number (ie. 1.1 ... 33.3) remain the same, to help you understanding what you moved.
<br/>If you're not happy with your modifications, you can reload the patches in their initial order with the "Reload" button or equivalent "File" menu entry.

## Renaming the patches

You can rename the patches, by right-clicking or clicking again once it is selected (double-click on Windows), on the name. Remember names are 16 characters long. Don't worry if you provide a name too long, it will be truncated without any warning.
<br/><img width="331" alt="image" src="https://user-images.githubusercontent.com/44524965/198902661-2ecec775-4819-45c9-b3c5-70a800b55918.png">

## Exporting 1 patch

This feature is the same than the “Export one patch” function of the Ampero Editor. We just thought it could be useful to have it here also, to easily use the “Replace” feature described below.
<br/>You like one of your patches but forgot to save it as a single-patch PRST file in the Ampero Editor?
<br/>Select the desired patch in the list, then click the "Export" button (or in the "Patch" menu), chose a filename, and save it.
<br/><img width="383" alt="image" src="https://user-images.githubusercontent.com/44524965/200187785-5f45db62-e12b-4d7a-a89a-3ebdf35aff0e.png">
<br/>The resulting file can be imported in your Ampero or used by the function below.

## Replacing 1 patch with another

Want to replace a patch with another one?
<br/>Simply select it in the list and click the "Replace" button (or in the "Patch" menu). Chose a file holding only 1 patch (created with the above function or with the Ampero Editor), and confirm the opening of the file.
<br/>Your patch will be replaced by the new one.
<br/><img width="383" alt="image" src="https://user-images.githubusercontent.com/44524965/200188001-cdc0620e-5b53-464e-be1d-d603ee338c7e.png">
<br/><img width="383" alt="image" src="https://user-images.githubusercontent.com/44524965/200188010-1906e1d6-4585-4af3-a092-4c7b83ea79f6.png">

You don't see these features? Try downloading the [latest release](https://github.com/ThibaultDucray/PatchOrganizer/releases/).

## Saving the file

Use the "Save as" button, or the "File" menu entry, and chose a file name.
<br/> Your file is ready to be used by your Ampero. Import it in your Ampero with the help of the Ampero Editor.

## Troubles?

If the Ampero says the file is not valid…
<br/>First try to toggle the "File" menu entry named "Tail bit" to the "Inverted" option. If it does not work better, set it back to "Normal" and please forget this option.
<br/><img width="462" alt="image" src="https://user-images.githubusercontent.com/44524965/198902860-50b23563-8c3b-4075-a925-00e721e7deb0.png">

Second, don't hesitate to send us the original and created files via the [Issues](https://github.com/ThibaultDucray/PatchOrganizer/issues) pages of this site, it will help us improve the software.
