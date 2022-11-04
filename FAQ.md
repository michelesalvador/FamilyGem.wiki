## Why on Android 13 I can't import a GEDCOM file or add any new media?
This is a bug of Family Gem 0.9.1 freshly installed (not upgraded) on Android 13.  
This bug will be fixed on the next release (version 0.9.2).
### Workaround
Downgrade Family Gem to version 0.9:
1. Export a ZIP backup of your tree, if any.  
[More about exporting a ZIP backup](https://github.com/michelesalvador/FamilyGem/wiki/Backup#zip-file-backup).
2. Uninstall Family Gem.  
Obviously this will delete all existing trees.
3. [Download Family_Gem_0.9.apk](https://www.familygem.app/apk/Family_Gem_0.9.apk) and install it.

Now you have a working version and you can:
* Recover the ZIP backup, if existing.
* Import a GEDCOM file.
* Add new media.

After giving permissions to access photos, videos, music and audio, you can also upgrade Family Gem to version 0.9.1.

## There is a lot of people on my tree, but I can't make them appear all in a diagram. Is it possible to display them all together?
Short answer: no, often you can't display all the persons in a single diagram.

In Family Gem the diagram is always centered on a single person (the yellow one). This person can have ancestors, descendants, siblings, spouses, uncles, nephews and cousins. These branches could be expanded indefinitely (at the moment the limit is 100 generations).  
But would be impossible to display other relatives, e.g. second cousins, because the connecting lines would start to cross each other, making the diagram unreadable.  
If you have realistic ideas on how to display everyone on a single diagram please contact me.

## How to add a child from a previous relationship?
Let's stay calm. This is perfectly possible with Family Gem.  
You can find help about that on [Multiple partners for one person](/michelesalvador/FamilyGem/wiki/Multiple-parners-for-one-person) and [Half siblings](/michelesalvador/FamilyGem/wiki/Half-siblings).

## Why are some texts not translated in my local language?
Probably you mean the names of "Other" facts and events in the person profile and in the family page.  
It's because Family Gem is based on [a library made by FamilySearch](/FamilySearch/gedcom5-java). These texts come from this library, and they are still not all translated.  
A simple translation system will be introduced for those who want to contribute.

## Could be possible to switch language inside the app?
At the moment no, there is no language choosing ability inside Family Gem.  
But a language picker it's planned to be added on a future release.

## Accented characters of an imported GEDCOM become gibberish
Probably your GEDCOM file is missing one line that indicates its encoding, that probably is UTF-8.  
One workaround is to open the GEDCOM file with a text editor and just below the first line `0 HEAD` add this line:
```
1 CHAR UTF-8
```

## Photos don't appear, there are only gray placeholders!
Probably you are using Family Gem 0.7.16 on Android 10.  
Sorry, it's a bug that has be fixed on version 0.8.  
Possibly you can adopt [some workaround](/michelesalvador/FamilyGem/issues/29#issuecomment-766345214).