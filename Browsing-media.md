<br>
By default the gallery displays nothing. You can display stuff by searching tags in the searchbar.
<br><br>

<img width="360" height="732" alt="main_gallery" src="https://github.com/user-attachments/assets/6d540827-ad66-40b0-a8cc-048db0d0eb68" />
<img width="360" height="732" alt="full_maingallery" src="https://github.com/user-attachments/assets/76813c19-f89c-487b-8aa7-529b8dcd395d" />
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
Here you can find the upload files, the searchbar based archive / delete, the dupplicate processing and the group alternate processing.
<br>
Detailed information [here](https://github.com/asadtoast/aether/wiki/Processing-functions)
<br><br>

<img width="360" height="732" alt="v6 2 1_processing_options" src="https://github.com/user-attachments/assets/433d25aa-2abe-43fb-b331-f0c7d326e251" />
<br><br>


## Settings
All settings for the app are contained here.
<br>

More info [here](https://github.com/asadtoast/aether/wiki/Settings)
<br><br>

## Search bar
The search bar works in the same fashion hydrus, you can search any namespaced tag you have in your system, _tag_ , _artist:_ , _system;_ , _meta;_ etc. 
<br>
Including multiple of them following the "contains all of them" logic ex: _tag1, separated tag, meta:something, system:filetype is not gif, system:untagged, system:duration > 1 seconds,_
<br>
You can also expect every other tag search context on the app to provide the tag suggestions as you type.
<br><br>

<img width="360" height="732" alt="v6 2 1_searchbar" src="https://github.com/user-attachments/assets/b4dc5e00-7455-499a-a83d-1c7466b5f9ea" />
<br><br>

## Media gallery
The gallery is enabled with "infinite" scrolling so, as long as there are files to display you can keep scrolling.
<br><br>
<img width="360" height="732" alt="full_main_gallery" src="https://github.com/user-attachments/assets/0a2b2d04-d847-4484-ae07-d106b59f75fe" />
<br><br>

### Fullscreen viewer
Click any thumbnail and the media viewer will appear. Based on the type of file you will see different layouts, but still fairly similar to each other.
<br><br>
<img width="360" height="732" alt="mp4_media" src="https://github.com/user-attachments/assets/91547e40-f958-453b-8f8f-bfdfa127d7d0" />
<img width="360" height="732" alt="jpg_media" src="https://github.com/user-attachments/assets/f497ad68-3369-4953-af06-f63e07f0d3b3" />
<img width="360" height="732" alt="webm_media" src="https://github.com/user-attachments/assets/087d21f0-6e19-4eb1-a58a-88d3bdba2605" />
<br><br>


All of them will have in common, at least the slideshow and delete icons located at the top right corner. And based on the filetype you will see a loop, mute (with memory across all media that defaults to mute on startup), subtitles and media playback controls.
<br><br>

You can swipe left / right to view the previous / next file in the queue. And you can swipe up from the bottom of the screen to show the alternates, tag and info panel. 
<br><br>

<img width="360" height="732" alt="v6 2 1_fullscreenviewer01" src="https://github.com/user-attachments/assets/0dc99301-89f8-4be4-a4cb-79c7e4d5e3da" />
<img width="360" height="732" alt="v6 2 1_fullscreenviewer02" src="https://github.com/user-attachments/assets/0bbe25f3-18bb-4442-b99c-16c696ec765e" />
<img width="360" height="732" alt="v6 2 1_fullscreenviewer03" src="https://github.com/user-attachments/assets/0793381a-08f5-423a-ab61-cbcc6dc72dbe" />
<br><br>


On the tag info panel, you can bulk add tags by using the same sintaxis as in the gallery searchbar, separated by commas.
<br>

There is a copy button and a paste button next to searchbar (this is not plaintext and only works within the app for now, and the paste button replaces the copy button once you click edit).
<br>

And right next to that button you can press the edit button to bulk remove them from the list (_remember to click the green tick icon to confirm changes_)
<br>

<img width="360" height="732" alt="v6 2 1_copyfunction" src="https://github.com/user-attachments/assets/393d88f1-51ea-4947-804a-0ce28220dfe0" />
<img width="360" height="732" alt="v6 2 1_pastefunction" src="https://github.com/user-attachments/assets/e74f4fa6-6259-47e5-8b2f-09a0e4a066f4" />
<br><br>

On this panel you can also do a couple more things, if you click the + icon next to the tag, it will be added to the gallery searchbar. And if you press the tag itself, the tag details panel will be displayed. 

Below that you can find two more buttons, a scrape tags and a inbox, archive and trash button. Over time different publicly available api parsers will be added to this context, for right now you can only parse from danbooru.
<br><br>

<img width="360" height="732" alt="scraper_dialog" src="https://github.com/user-attachments/assets/14471e59-5f0c-4050-82f7-cfa49a04a641" />
<img width="360" height="732" alt="viewer_info_panel_options" src="https://github.com/user-attachments/assets/db5db268-3c26-4ac3-8d25-728d977bba7c" />
<br><br>

Also, the info panel, here some relevant information for the file will be displayed.



### Main gallery

While on the gallery you can select multiple files by press holding onto a file and the select menu will appear.
<br><br>
<img width="360" height="732" alt="select_dialog" src="https://github.com/user-attachments/assets/7178cd05-971f-42e8-8393-6e33f7a64896" />
<br><br><br>

There are two ways to work with the select function, you can either select manually individual files like you would on your phone or you can create a range (same like selecting with the shift key on windows) by press holding to a second file to select everything in between your first and second file.
<br><br>

There is a slight difference between this and the windows function, here the select range works between the last selected and wherever you hold click next, that means you could select three or four sparse files then select a range, some more files, then another range... 
<br><br>

<img width="360" height="732" alt="individual_select" src="https://github.com/user-attachments/assets/d74f44f4-a1af-4894-878c-7005d3acb8ff" />
<img width="360" height="732" alt="range_select" src="https://github.com/user-attachments/assets/6626be94-b0ca-4e44-8886-b23c660614e9" />
<br><br>


In this interface you also have a couple of functions:
* Add / remove tag from selected
* Link selected as related
* Trash selected
* Archive selected
* Inbox selected


The add / remove tag function is capable of adding / removing multiple tags at the same time following the same logic as the searchbar.
<br>

<img width="360" height="732" alt="v6 2 1_addremovetoselected" src="https://github.com/user-attachments/assets/c47b84f4-3a16-4f54-8f3c-8696ddfd9cf7" />
<br><br>
 
## **IMPORTANT**

The gallery will load thumbnails in two different ways, for anything over "Gallery columns >= 3" all displayed thumbnails will use the preexisting hydrus thumbnails* for those files. Bear in mind that anything below that will be loaded at full resolution (within the same square), so files may take longer to load.

*If you are using a bigger screen device and thumbnails seem blurry, you can change the hydrus thumbnail resolution in the client for a sharper look in the gallery, bear in mind that this will also increase the stored thumbnail size.

<img width="1137" height="819" alt="hydrus_thumbnail_settings" src="https://github.com/user-attachments/assets/3d9b0a86-76bb-4ea1-bdfb-6823d7f33ae3" />



