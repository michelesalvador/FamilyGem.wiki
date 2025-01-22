You was working on your family tree. At some point Family Gem crashed.  
You still see your tree in **Trees** list, but the tree doesn't open anymore, displaying only the message:
> Can't get useful data.

## Further investigation
To see the content of the tree file, make sure that [Advanced tools](/michelesalvador/FamilyGem/wiki/Advanced-tools) is switched on.  
Then go to **Trees** → **⋮** menu → **Save ZIP backup** and export the ZIP file somewhere on your device.  
Inside this ZIP file you can find the _tree.json_ file, which is an exact copy of the tree file used internally by Family Gem.  
Probably you will observe that _tree.json_ is a 0 byte, completely empty file.  
This is the definitive proof that your tree data is lost.  
We are very sorry for that.

## Disaster reason
The most notable reason of an empty tree file is that the app crashed exactly on the same moment of saving.  
We are talking about a coincidence of thousandths of a second. It is rare, but it can happen, especially with a large tree.

Probably **Trees** → ⚙️ **Settings** → **Auto save** is switched on.  
This means that the file is saved automatically immediately after each single modification on the tree.  
This increase the probability that a crash occurs exactly during a saving.

## Recover the tree
You could recover your broken tree in these cases:
* **[Local backup](/michelesalvador/FamilyGem/wiki/Backup#local-backup) was activated** before the crash.  
Then you can go to **Trees** → ⚙️ **Settings** → **Local backup** → **Recover** → your tree's last backup → **Recover**.
* A **ZIP backup of your tree has been exported** before the crash.  
Then you can re-import it with **Trees** → <img src="https://familygem.app/img/fab.svg" align="top"> → **Recover a ZIP backup**.
* **Your tree has been shared** not before a month ago.  
A shared tree is kept on the online server for one month, then it's automatically deleted.  
You can find it following a link similar to https://www.familygem.app/share.php?tree=20251231120000.
* **Your tree was exported as a GEDCOM file** before the crash.  
Then you can re-import it with **Trees** → <img src="https://familygem.app/img/fab.svg" align="top"> → **Import a GEDCOM file**.
* Last chance is to take advantage of the [automatic Google backup](/michelesalvador/FamilyGem/wiki/Backup#automatic-google-backup).  
Simply uninstall Family Gem and reinstall it from the Play Store or from an APK.