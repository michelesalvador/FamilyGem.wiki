## Automatic Google Drive backup
Starting from Android 6, an automatic backup system is provided, that lets you store up to 25 MB per app in your Google Drive.

You can verify that this service is active in the Google Drive Android app: on an Android device, open the **Drive** app 🡒 **☰** 🡒 **Settings** 🡒 **Backup and reset**. Here verify that **Back up to Google Drive** is switched on.  
This backup is made automatically only on certain conditions, but you can always tap **Back up now** to perform it when you prefer.  
This backup includes all the media that are stored on the app "external storage", that is _/Android/data/app.familygem/files_.

You can see a list of apps that have been backed up in the **Drive** app under **☰** 🡒 **Settings** 🡒 **Backups**, tapping your device's backup 🡒 **App data**.

With this automatic Google Drive backup, when you uninstall and reinstall Family Gem <u>on the same device</u>, you will immediately find the backed-up trees, including the media files.

## ZIP file backup
Family Gem allows you to export and re-import a tree in a single ZIP file that includes:
- The tree file (an exact copy of the Json file used internally by Family Gem)
- All the media files collected in a single _media_ folder

To export a ZIP backup of a tree, first of all you must [show the advanced tools](/michelesalvador/FamilyGem/wiki/Advanced-tools), then in the **Trees** page tap on the **⋮** menu 🡒 **Save ZIP backup**.

You can now re-import this ZIP backup from Family Gem installed on any Android device.  
To import the ZIP backup, from the **Trees** page tap on <img src="https://www.familygem.app/img/fab.svg" align="top"> 🡒 **Recover a ZIP backup**.

## Share the tree
Another option to backup a tree is to use the sharing feature of Family Gem.  
You could share a tree and then get it back on your devices by following the corresponding link (something like _https://www.familygem.app/share.php?tree=20203112120000_).  
Share a tree means that you upload a copy of the tree on a server online, where it will be kept for one month, available for download by everyone has the link.

To share a tree, open the **Trees** page, tap on the **⋮** menu beside the tree, then select **Share**.

The sharing system uses exactly the same ZIP files that you produce saving a ZIP backup.  
So you can recover a ZIP shared tree with **Trees** 🡒 <img src="https://www.familygem.app/img/fab.svg" align="top"> 🡒 **Recover a ZIP backup**.

