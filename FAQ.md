## There is a lot of people on my tree, but I can't make them appear all in a diagram. Is it possible to display them all together?
Short answer: no, often you can't display all the persons in a single diagram.

In Family Gem the diagram is always centered on a single person (the orange one). This person can have ancestors, descendants, siblings, spouses, uncles, and from version 0.8 will have also nephews and cousins. These branches could be expanded indefinitely (at the moment the limit is 100 generations).  
But would be impossible to display other relatives, e.g. second cousins, because the connecting lines would start to cross each other, making the diagram unreadable.  
If you have realistic ideas on how to display everyone on a single diagram please contact me.

## Photos don't appear, there are only gray placeholders!
Probably you are using Family Gem 0.7.16 on Android 10.  
Sorry, it's a bug that will be fixed on the next release.  
Meantime you can adopt [some workaround](/michelesalvador/FamilyGem/issues/29#issuecomment-766345214).

## Why are some texts not translated in my local language?
Probably you mean the names of facts and events in the person profile and in the family page.  
It's because Family Gem is based on a library made by FamilySearch. In this library these texts are hard-coded in English and at the moment no translation system is provided.  
I opened an [issue about this problem](/FamilySearch/gedcom5-java/issues/20). We are looking for a solution.

## The marriage seems the only possible relationship. Can I choose other types of relationship?
At the moment no. But I'm working on it.  
See the [issue about relationship types](/michelesalvador/FamilyGem/issues/37).

## Could be possible to switch language inside the app?
No, there is no language choosing ability in Family Gem and it's not planned to be added.  
Family Gem follows the common practice in Android that the app tries to adapt to the device locale.