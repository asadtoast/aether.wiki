Here you can process files in four different ways:
<br><br>
<img width="360" height="732" alt="v6 2 1_processing_options" src="https://github.com/user-attachments/assets/f14950d7-0048-4c97-966d-ac341f2e2157" />

* Upload files
* Archive / delete
* Duplicate processing
* Group dupplicate processing
<br><br>

## Upload files
Allows you to upload any amount/type of files to hydrus with some options;

**_Delete originals after upload_**: will delete the selected files from your local storage only when the files have been succesfully uploaded.


**_Force reupload if previously deleted_**: even if the files are still in the trash, this will reupload and permanently delete the other and cleanup all previous tags/relations associated with the file.

Any amount of tags can be added to all files on upload even if not present on the wiki. Ex: _at, series:the cat, character:cat, system:no sound..._

**_Upload as ordered sequence_**: If uploading related files, you can define their relation but selecting a category as to which they can be assigned (this categories can be freely modified on the settings menu as well as what you want to call each item, be it a page, a fold, and item, a version...). When placing a title you will be notified if there is set already named the same to prevent you from combining multiple different sets.

**_Link files as Hydrus Alternates_**: This will preestablish a relation between all selected files to avoid going through the duplicate processing filter between themselves.
<br><br>

<img width="360" height="732" alt="v6 2 1_uploadfiles01" src="https://github.com/user-attachments/assets/b1972016-77cc-4410-a86b-7147594391f5" />
<img width="360" height="732" alt="v6 2 1_uploadfiles02" src="https://github.com/user-attachments/assets/777946bd-e2ff-4d10-8530-40a76bb998bd" />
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
* Delete both ( Sends both to trash )
* False positives ( Discards them as a match )
* Undo ( Goes back )
* Skip ( Skips pair, and will be reloaded on the next batch on the queue )
<br>


<img width="360" height="732" alt="v6 2 1_duplicateprocessing02" src="https://github.com/user-attachments/assets/ed0192d7-7c75-4d96-b601-aca925d02d96" />
<img width="360" height="732" alt="v6 2 1_duplicateprocessing01" src="https://github.com/user-attachments/assets/c516ff3f-9736-474f-922a-775d3ea09e28" />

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


<img width="360" height="732" alt="v6 2 1_groupduplicateprocessing01" src="https://github.com/user-attachments/assets/82e633ec-2286-40cc-ab5f-9faeffa820f5" />
<img width="360" height="732" alt="v6 2 1_groupduplicateprocessing02" src="https://github.com/user-attachments/assets/80f92f0e-7e8c-483d-af51-7d3b499a9d0a" />
<img width="360" height="732" alt="v6 2 1_groupduplicateprocessing03" src="https://github.com/user-attachments/assets/1a25108e-42ce-4eb9-9f7c-7f72d1654688" />
<br><br>


Note that, to get duplicates you need to process your gallery through the hydrus duplicate preparation process.
<br>

<img width="505" height="373" alt="hydrus_duplicate_processing" src="https://github.com/user-attachments/assets/baa59d4d-209d-4f1d-8d6c-70eb0ed7b2eb" />
<br><br>


