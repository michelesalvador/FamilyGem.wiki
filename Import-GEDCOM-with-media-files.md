You have a GEDCOM file with a bunch of media files, and you want to import everything in Family Gem.  
Well, that’s possible!

## Import the GEDCOM
If you open your GEDCOM file (e.g. _myAncestry.ged_) with a text editor, probably you will find lines like this:
```
FILE C:\Users\Marge\Documents\images\Homer Simpson.jpg
```
That's a path in the Windows file system and obviously has no meaning in Android.  
But there is no need to replace it with any Android path.  
The important part is only `Homer Simpson.jpg`, and Family Gem knows it!

To import your GEDCOM file full of Windows/Mac/Linux `FILE` paths, follow these steps:
1. Take _myAncestry.ged_ as it is (no need to replace any path).
2. Upload it into the folder you prefer on the Android device, e.g. _Documents_.  
Alternatively you can upload it on your Google Drive.
3. In Family Gem go to **Trees** → <img src="https://familygem.app/img/fab.svg" align="top"> → **Import a GEDCOM file** → Find _myAncestry.ged_.
4. The _myAncestry_ tree will appear in the **Trees** list.

## Copy the media files
In addition to importing the GEDCOM file, you should duplicate the media files inside a folder of your Android device.  
While virtually any folder on your Android device can be used, it's strongly recommended to use a folder _owned_ by Family Gem.  
We specifically recommend placing your media files in the already existing folder:
```
 Your device/Android/media/app.familygem
```
Or in any sub-folder you may create inside this.

## Eventually, link the media folder
Now you can link one or more folders that contain the media files:
1. In Family Gem go to **Trees** → **⋮** menu → **Media folders**.
2. Tap <img src="https://familygem.app/img/fab.svg" align="top"> → Select the media folder → Allow access to it.
3. The folder name and path will appear on the list.
4. Go back, just open your tree and voilà, images.