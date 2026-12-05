# dlorg README

## What's dlorg  
dlorg is a bash script that automatically scan your download folder and organizes it by file types, by moving the file to it's correspondant category folder. The filetype is descided by it's file ending. Files with a file endning that dosen't match any category and are not excluded will be moved to the folder "07_others".

## Requirments
    ### dlorg is made for a Linux system.
    ### dlorg requiers 'inotifywait' to be installed for the automation to work.

## Script structure and main functions

### 1. Setup
## 1. WATCH_DIR & FALLBACK_CATEGORY
<p> 
1. Declaring the folder where <em>dlorg</em> is working, called <em>"WATCH_DIR"</em>.<br>
- Standard "WATCH_DIR" is set to <em><strong>"HOME/Downloads"</em></strong>
2. Declaring the folder where unidentified filetypes is moved, called <em>FALLBACK_CATEGORY</em>.<br>
strong><br>
- Standard "FALLBACK_CATEGORY" is set to <em><strong>"07_other"</em></strong><br>
<p>inotify-tools/inotify-tools/blob/master/INSTALL<br>
3. Declaring excluded extensions and files.<br>
4. Declaring file categories, folder names and the included extensions/filetypes.<br>
5. Checking for the required "inotify-tools". <br>https://github.com/
</p>


### 2. categorization
<p> 1. "get_extension" declares the filename and the extention by cleaning and separating the two,<br> using "." as the separator.<br>
<em>- files with a filename without a "." in the filename will not be effected by dlorg.</em><br>
2. Excluded extensions and files are identified and ignored by the script.<br>
3. "get_category" sorts the different extensions either to it's corresponding category or the <em><strong>FALLBACK_CATEGORY.</em></strong>
</p>


![watch_dir](screenshots/watch_dir.png)



## Excluded files
The following files/filetypes are excluded in dlorg and will not be affected by it's actions. You can add/remove an extension by editing the folowing parts of the script (use with care).

![Excluded files](screenshots/excluded.png)

### Excluded extensions original settings (recommended):
```
- "crdownload"
- "part"
- "temp"
- "tmp"
```

### Excluded files original settings (recommended):
```
- "dlorg"
- ".gitignore"
- ".DS_Store"
- "Thumbs.db"
```

## Categories, folders and filetypes suported by dlorg
(standard settings - recommended)
### Document (01_document)
Filetypes (file-endnings):
- .docx, .doc, .txt, .odt, .rtf, .md
### Presentation (02_presentation)
Filetypes (file-endnings):
- .pdf, .ppt, .pptx
### Image (03_image)
Filetypes (file-endnings):
- .jpg, .jpeg, .png, .gif, .bmp, .tiff
### Audio (04_audio)
Filetypes (file-endnings):
- .mp3, .wav, .flac, .aac, .ogg, .m4a, .aiff
### video (05-video)
Filetypes (file-endnings):
- .mp4, .mkv, .avi, .mov, .plv, .wmv, .webm
### Data (06_data)
Filetypes (file-endnings):
- .csv, .json, .xml, .yaml, .sql, .db, .sqlite, .xls, .xlsx
### Other (07_other)
- Files with a file endning that dosen't match any category and are not excluded will be moved to the folder "07_others".

### Editing the categories
You can add/remove a filestype from a category by editing the "declare -A FILE_CATEGORY" part of the script:
![file_category](screenshots/file_category.png)

![adding new filetypes](screenshots/add_filetype.png)

