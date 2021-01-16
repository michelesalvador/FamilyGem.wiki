You created an amazing family tree on a desktop program (or online website) and you want to import it in Family Gem.<br>
You can do that through a [GEDCOM file](/michelesalvador/FamilyGem/wiki/What-is-a-GEDCOM-file).

To import a GEDCOM file into Family Gem follow this steps:
1. From your desktop or online application export the GEDCOM file, e.g. _myAncestry.ged_.
2. Upload _myAncestry.ged_ in any folder of your Android device, for example _Documents_.<br>
Alternatively upload it on a cloud service (Google Drive, Dropbox…).
3. In Family Gem go to `Trees` › `➕` › `Import a GEDCOM file`.
4. In the Android file picker find _myAncestry.ged_.
5. A tree titled _myAncestry_ will appear in the list.

### Open failed: EACCES (Permission denied)
In some circumstances the GEDCOM file is not readable.<br>
A possible solution is to upload the file in the app storage, that is:
```
/Android/data/app.familygem/files/myAncestry.ged
```
Family Gem should have full reading access to this path.