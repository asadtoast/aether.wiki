Here you can process files in three different ways
<br><br>
<img width="360" height="732" alt="processing_options" src="https://github.com/user-attachments/assets/107f7d07-9a4f-4e48-92e6-d6adf940f641" />


* Archive / delete
* Duplicate processing
* Group dupplicate processing
<br><br>


## Archive / delete
In a similar fashion to hydrus you get four options, go back, skip, archive and delete. There is a slight difference in behaviour compared to hydrus, decisions are applied as you go, that means if you close the app the changes are already processed, only when going back decisions are reverted (_or reapplied if you will..._)
<br>

Along with this there are two other conveniences, a top center "remaining" counter (_which applies to the current searchbar context_) and a small info panel on the top right corner. 
<br>

This panel will display relevant information based on the filetype, like your filesize, resolution, tag count, duration, framerate...
<br>


<img width="360" height="732" alt="archive_delete_example" src="https://github.com/user-attachments/assets/cbbd9761-4bbd-4f53-acc0-7fbb9d02d793" />
<br><br>

## Duplicate processing
A simplified version of hydrus duplicate processing will be available here.
<br>

Here you can see a similar interface to the archive / delete window. Decisions here are also applied as you go. 
<br>

You can quickly switch back and forth between files of a duplicate pair by press holding the screen. 
<br>

Your choices are a little bit more limited than hydrus but should be plenty for normal day to day use:
<br>
* A is better ( Discards the other )
* B is better ( Discards the other )
* Alternates ( Marks them as related )
* False positives ( Discards them as a match )
* Delete both ( Sends both to trash )
* Undo ( Goes back )
* Skip ( Skips pair, and will be reloaded on the next batch on the queue )
<br>

<img width="360" height="732" alt="dup_processing_A" src="https://github.com/user-attachments/assets/844f6f72-394d-442b-875c-5a86e17c2f39" />
<img width="360" height="732" alt="dup_processing_B" src="https://github.com/user-attachments/assets/47cefb87-bc76-4665-8344-8ba5b4179547" />

<br><br>

## Group duplicate processing
This page allows you to batch process bigger amounts of related files.
You can move quickly between files by pressing either on the left or right of the screen. 
<br>

As of right now, this function is in a primitive state, meaning that the options available to do stuff with alternates are fairly limited. This is mainly a way to go through duplicated / related files way faster than comparing them to each other on the normal duplicate processing.
<br>

Available options are as follows:
* Set king (establishes the others as peasants)
* Alternates (establishes the related relationship for all displayed files)
* Skip (skips to the next one, and will be reloaded in the next loaded batch)
* Delete this (this WILL delete only the currently displayed file, not remove from the group, DELETE)
* Delete all (all files will be sent to the trash)
* False Pos. (breaks the relation between the displayed files)
<br>

<img width="360" height="732" alt="group_alternate_processing_1" src="https://github.com/user-attachments/assets/96328c87-022d-496d-b70a-6600b321985e" />
<img width="360" height="732" alt="group_alternate_processing_2" src="https://github.com/user-attachments/assets/9c825387-f7ea-48dd-af3e-a868544256d4" />
<img width="360" height="732" alt="group_alternate_processing_3" src="https://github.com/user-attachments/assets/873691c7-489f-4899-8e98-eb32b0ca4f95" />


<br><br>


Note that, to get duplicates you need to process your gallery through the hydrus duplicate preparation process.
<br>

<img width="505" height="373" alt="hydrus_duplicate_processing" src="https://github.com/user-attachments/assets/baa59d4d-209d-4f1d-8d6c-70eb0ed7b2eb" />
<br><br>


