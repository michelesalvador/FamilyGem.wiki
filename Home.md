# Family Gem Help
This wiki is primarily intended to provide support in using the Family Gem app.

<hr>

## From version 1.2 media loaded from external folders are slower
Family Gem from version 1.2 has redesigned the access to media files.\
The app does no more need storage write or read permission.\
Unfortunately you may experience slower access to media files if these are loaded from an "external" folder.\
To fix this you have two possible solutions:

### Solution A: copy media files to "internal" app storage
Make sure you have linked your media folder:\
☰ → **Media** → **⋮** → **Media folders** → <img src="https://familygem.app/img/fab.svg" align="top"> → Select folder from your device\
If the media folder is linked correctly you can see your media displayed in the Media list.

Then you can copy media files from external folder to tree "internal" storage:\
☰ → **Media** → **⋮** → **Copy to app storage**

### Solution B: keep media files in proper external folder
If you want to keep media files in some external folder, the best is to place them here:\
_Android/media/app.familygem_ (or in a sub-folder)

You must add this folder in:\
☰ → **Media** → **⋮** → **Media folders**

Both these solutions should speed up the access to media files.