<br>
By default the gallery displays nothing. You can display stuff by searching tags in the searchbar.
<br><br>

<img width="360" height="732" alt="main_gallery" src="https://github.com/user-attachments/assets/6d540827-ad66-40b0-a8cc-048db0d0eb68" />
<img width="360" height="732" alt="full_main_gallery" src="https://github.com/user-attachments/assets/112e2bd0-56f0-425f-acd2-70061e33ea57" />
<br><br>

Going from left to right top to bottom the functions are as follows:

* Tag wiki
* Is trash toggle
* Ascendent / descendent
* Sorting type
* Processing functions
* Settings
------------
* Search bar
---------------
* Media gallery
<br>

## Tag Wiki
Access to the personal wiki and its functions
<br>
Detailed info [here](https://github.com/asadtoast/aether/wiki/Tag-wiki)
<br><br>

## Trash
To keep the tag search function while in trash mode, I made it a toggle, that means you will still need to write at least one tag to display anything (ex: _system:everything_)
When pressed, the trash icon will switch to red so you know you are searching within trashed files.
<br><br>

## Ascendent / descendent
Self explanatory, this will morph to a reload icon when the selected sorting type is random.
<br><br>

## Sorting type
For now you can sort by Imported date, Hash (Alphanumeric), File size, Duration, Framerate and Random.
<br><br>

## Processing functions
Here you can find the searchbar based archive / delete and the dupplicate processing functions.
<br>
Detailed information [here](https://github.com/asadtoast/aether/wiki/Processing-functions)
<br><br>

## Settings
App settings
<br><br>

## Search bar
The search bar works in the same fashion hydrus, you can search any namespaced tag you have in your system, _tag_ , _artist:_ , _system;_ , _meta;_ etc. Including multiple of them following the "contains all of them" logic ex: _tag1, separated tag, meta:something, system:filetype is not gif, system:untagged, system:duration > 1 seconds,_
<br><br>
## Media gallery
The gallery is enabled with "infinite" scrolling so, as long as there are files to display you can keep scrolling.
<br>
Click any thumbnail and the media viewer will appear. Based on the type of file you will see different layouts

While on the gallery you can select multiple files by press holding onto a file and the select menu will appear.
<br><br>
<img width="360" height="732" alt="select_dialog" src="https://github.com/user-attachments/assets/90330c72-e0cb-4f1c-b54c-040a83d68eba" />
<br><br>

There are two ways to work with the select function, you can either select manually individual files like you would on your phone or you can create a range (same like selecting with the shift key on windows) by press holding to a second file to select everything in between your first and second file. 
<br><br>
<img width="360" height="732" alt="single_select" src="https://github.com/user-attachments/assets/d4a0a393-d1c3-4a6f-a0da-6d4f8ea28fe5" />
<img width="360" height="732" alt="range_select" src="https://github.com/user-attachments/assets/a629b2fa-a4cd-4850-8d05-862824710a95" />
<br><br>

In this interface you also have a couple of functions:
* Cancel
* Selected display
* Add / remove tag function
* Inbox selected
* Archive selected
* Trash selected

The add / remove tag function is capable of adding / removing multiple tags at the same time following the same logic as the searchbar.
<br><br>
 
## **IMPORTANT**

The gallery will load thumbnails in two different ways, for anything over "Gallery columns >= 3" all displayed thumbnails will use the preexisting hydrus thumbnails* for those files. Bear in mind that anything below that will be loaded at full resolution (within the same square), so files may take longer to load.

*If you are using a bigger screen device and thumbnails seem blurry, you can change the hydrus thumbnail resolution in the client for a sharper look in the gallery, bear in mind that this will also increase the stored thumbnail size.

<img width="1137" height="819" alt="hydrus_thumbnail_settings" src="https://github.com/user-attachments/assets/3d9b0a86-76bb-4ea1-bdfb-6823d7f33ae3" />



