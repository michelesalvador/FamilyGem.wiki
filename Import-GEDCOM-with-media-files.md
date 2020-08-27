You have a GEDCOM file with a bunch of media files, and you want to import everything in Family Gem.<br>
Well, that’s possible!

Open your GEDCOM file (e.g. _tree.ged_) and look to the properties after the `FILE` (or `_FILE`) tags.<br>
Are these paths absolute or relative?

## Absolute paths
Suppose that in _tree.ged_ you find absolute paths, like this:
```
FILE C:\Users\Michele\Documents\images\Homer Simpson.jpg
```
This is a path in the Windows file system and obviously has no meaning in Android.<br>
But there is no need to replace it with any Android path!

To import your GEDCOM with absolute Windows/Mac/Linux paths, follow these steps:
1. Take the _tree.ged_ file as is (no need to change any path).
2. Upload it to the folder you prefer in the Android device. 
3. Upload to the same folder _Homer Simpson.jpg_ and all other media files. 
4. In Family Gem go to `Trees › + › Import a GEDCOM file` and find your copy of _tree.ged_.
5. That's it, Family Gem will look for _Homer Simpson.jpg_ in that Android folder.

You can see this folder listed under `Trees › ⋮ › Info › Media folders`.

The paths in your media records are not modified by Family Gem during the import.<br>
Family Gem always searches each media file with its absolute path. But if not found, the important part _Homer Simpson.jpg_ is taken and searched in all the `Media folders`.