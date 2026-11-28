
<img width="360" height="732" alt="v6 2 1_settings01" src="https://github.com/user-attachments/assets/d80a10dd-eeb4-40b9-ae1c-6c80a694d021" />
<img width="360" height="732" alt="v6 2 1_settings02" src="https://github.com/user-attachments/assets/30f887dd-e8dc-435c-a230-6a7e7578a6ec" />/>
<br><br>

Here you can adjust some general settings for the app:
* Hydrus connection
* File and tag domains
* Darkmode
* Privacy mode
* Gallery settings
* Comic and sequence settings
* Duplicate processing settings
* Content filters
<br><br>


## Hydrus connection
Self explanatory, you should place here your computer / server (wherever you have hosted hydrus) ip address, the configured hydrus port (_by default 45869_) and the hydrus API key.
<br><br>

## File and tag domains
File domain allows you to choose from which domain files will be retrieved for operations across the whole app. **_Combined file domains are not currently supported._**
<br>

Tag domain determines the source for all tags across the app including the tag wiki. (All your search, suggestions, per image tag info will be retrieved from the selected domain here) **_Combined tag domains are currently not supported._**
<br>

Backup domain, the app automatically creates a backup of everything, available tags, descriptions, aliases, config from every file and tag domain and stores it on your hydrus server as a zip file. (It's good practice to also take some manual backups once in a while, the app is not perfect...)

## Darkmode
Right now darkmode is set by default and white mode is still being worked on, so expect some strange colors / icons on the non darkmode setting.
<br><br>

## Privacy mode
This toggle essentially disables most keyboards suggestions (and its default autotraining) function and treats every field you write on as a password field so, in theory, whatever you write is not used for dictionary training and should not be stored anywhere.
<br><br>

## Gallery settings
This is your grid size for the gallery view, there is a slight difference in behaviour for grid sizes smaller and equal than two, as a way to allow for higher quality visualization, when set to either one or two the gallery will stop loading hydrus thumbnails and use the full file size image as a the thumbnail, bear in mind that loading speed will by affected by this.
<br><br>

## Comic & Sequence settings
This applies to the upload feature.
<br>

**Sequence namespaces:** when uploading a set of files, you can choose how do you interpret that set, be either a comic, a pool, a set, manga... this field allows you to define what gets shown in that context.

**Page namespace:** to display alternates in a somewhat organized way I added a function to sort them based on the number present on a namespace, which is, whatever you write here, by default "page" should do the trick for mostly everything.
<br><br>

## Duplicate processing settings
This slider allows you to change the search distance of the duplicate processing filter, with the same reasonable steps as in hydrus.
<br><br>

## Content filters
Allows you to hide files types from view, as of right now, PDF, PSD and ZIP (mainly for the wiki backup) are supported.
<br><br>





