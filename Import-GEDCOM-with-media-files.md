You have a GEDCOM file with a bunch of media files, and you want to import everything in Family Gem.<br>
Well, that’s possible!

Open your GEDCOM file (e.g. _tree.ged_) and look to the properties after the `FILE` (or `_FILE`) tags.<br>
Are these paths absolute, relative or file name only?

### Absolute paths
Suppose that in your _tree.ged_ you find absolute paths, like this:
```
FILE C:\Users\Michele\Documents\images\Homer Simpson.jpg
```
This is a path in the Windows file system and obviously has no meaning in Android.<br>
But there is no need to replace it with any Android path!

To import your GEDCOM with absolute Windows/Mac/Linux paths, follow these steps:
1. Take the _tree.ged_ file as is (no need to change any path).
2. Upload it to the folder you prefer in the Android device. 
3. Upload to the same folder _Homer Simpson.jpg_ and all other media files. 
4. In Family Gem go to `Trees` › `➕` › `Import a GEDCOM file` and find your copy of _tree.ged_.
5. That's it, Family Gem will look for _Homer Simpson.jpg_ and all the other files in that Android folder.

### Relative paths
Your _tree.ged_ references media files with relative paths, like this:
```
FILE photos/Homer Simpson.jpg
```
You can import the GEDCOM to Family Gem including the media as follows:
1. Put _tree.ged_ in some folder of Android, e.g. _Documents/tree.ged_. 
2. From Family Gem, import it.
3. Upload the _photos_ directory with all the images exactly where _tree.ged_ was imported from.<br>
In our example will be _Documents/photos/Homer Simpson.jpg_.<br>
Yes, you can do it after the import, too. 
4. Just open your tree and voilà, images.

### File name only
```
FILE Homer Simpson.jpg
```
Do like "Absolute paths".

## Deepening
The paths in the media records are never modified by Family Gem during the import of your GEDCOM.<br>
Family Gem simply takes the path from where you imported the GEDCOM and add it to a media folders list.<br>
You can see these media folders listed under `Trees` › `⋮` › `Info` › `Media folders`. At the moment it's not possible to edit this list.

When you browse a tree, Family Gem takes the media file path and performs different searches to find the file, maybe searching into each media folder.
||Media folder|File path|
|-|-|-|
|Absolute path||`/storage/emulated/0/Documents/Homer Simpson.jpg`|
|Relative path|`/storage/emulated/0/Documents/`|`photos/Homer Simpson.jpg`|
|File name only|`/storage/emulated/0/Documents/`|`Homer Simpson.jpg`|

