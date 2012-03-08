# Download Page
This page lists latest builts of kindlepdfviewer. You can also consider it as an unofficial changelog. ;-P

## Features under development

* manual page crop
* menu in reading mode
* 90 degree rotation support

## Changes to be included in next release 

* djvu support
* human readable and editable settings files
* new key binds `Home`, used to exit program directly while reading
* one bug fix in fit-to-content mode
* two bug fixes in two column mode
* compile with optimization option, much faster
* jump history can be restored when you open the book next time
* notes support for jump history. notes are auto generated according to the TOC section where the page is in. you can change it by editing the book setting file (the one that generated in the same directory with your book).
* new two column mode without margins, invoked by `Shift`+`F`
* improved filechooser: 
  * navigate throughout entire filesystem
  * manage unreadable dirs
  * show current path on last line;
* "single file mode": if kpdfview called without any file/folder param, open last viewed file;
* Bug fix in reading Table of Content
* duokan style menu item shortcuts
* fast jump by percent, refer to the **move section** in [Short Cut Guide][shortcut_guide].
* the behavior for page turn is now consistent with kindle native reader in fit_to_content_width mode. (i.e. do a real page turn until hit page bottom)
* you can now change default settings for your reader in `.reader.kpdfview.lua`. refer to **settings section** of [user guide][user_guide].


## [kindlepdfviewer-09c6c10][09c6c10]

* bug fix in toc entry, delete empty boxes at the end of the entry (please fire a bug report if you still find empty boxes in TOC entry)
* bug fix in shiftmode and altmode recording
* bug fix in refreshing screen after kpdfviewer exits
* bug fix in filesearcher. (search recursively now)
* landscape five up support in two-column mode


## [kindlepdfviewer-de1725d][de1725d_two_columns]

* add two-column zoom mode, please refer to [this post][de1725d_release_note]. dpavlin also made a [video demo][two_column_demo] ;-)
* switch BACK and ALT+BACK key binding
* bug fix in font reseting 
* add font menu in search result window


[09c6c10]:https://github.com/downloads/houqp/kindlepdfviewer/kindlepdfviewer-09c6c10.zip

[de1725d_two_columns]:https://github.com/downloads/dpavlin/kindlepdfviewer/kindlepdfviewer-de1725d.zip
[de1725d_release_note]:http://www.mobileread.com/forums/showpost.php?p=1986344&postcount=93
[two_column_demo]:http://www.youtube.com/watch?v=moiRFi6Ttp4

[shortcut_guide]:https://github.com/hwhw/kindlepdfviewer/wiki/ShortCutsForPdfReader
[user_guide]:https://github.com/hwhw/kindlepdfviewer/wiki/Userguide
