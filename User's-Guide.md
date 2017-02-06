About
-----
Librerator is a multi-format ebook reader for Kindle 2, Kindle DX, Kindle 3 and Kindle 4 Non-Touch. It is a fork of KindlePDFViewer. It consists of several components, each of which supports the following file types:
- PDFReader (uses mupdf library) - pdf, cbz, zip (cbz with zip extension)
- DjVuReader (uses djvulibre library) - djvu
- CREReader (uses crengine library) - epub, mobi, fb2, html, chm, txt, rtf, doc, xps, zip (fb2 with zip extension)
- KOPTReader (uses k2pdfopt library) - reflow reader for pdf and djvu files
- PicViewer (uses libjpeg library) - jpg/jpeg


Installation
------------

**K2/KDX/K3** (tested only on K3).
- install [jailbreak](http://wiki.mobileread.com/wiki/Kindle_Hacks_Information#Jail_break_JB)
- install a launcher, one of:
    - [launchpad](http://wiki.mobileread.com/wiki/Kindle_Hacks_Information#Launchpad_LP) (kite should also work, but I didn’t test that)
    - [KUAL](https://www.mobileread.com/forums/showthread.php?t=203326) NOTE requires (it is not optional) [MMK](https://www.mobileread.com/forums/showthread.php?t=233932)
- download [librerator-R2.zip](http://www.mobileread.com/forums/showthread.php?t=198742) and put it on your Kindle in “customupdates” folder
- press Shift-Shift-I and wait about a minute.
- press Shift-Shift-Space

You can now start Librerator pressing Shift-L-L.

**K4NT**
- install [jailbreak](http://wiki.mobileread.com/wiki/Kindle4NTHacking)
- install [Kite](http://www.mobileread.com/forums/showthread.php?t=168270)
- download [librerator-R1.zip](http://www.mobileread.com/forums/showthread.php?t=198742) and extract its contents to your Kindle's flash root

**UPDATE:**
Good news for K4NT users - **lovexiuxiu** posted update package for installing Kite on K4NT. You can get it [here](http://www.mobileread.com/forums/showpost.php?p=2373962&postcount=43).
As far as I know, you don't even need jailbreak now. All you need is to download the file *update_kite_0.0.1_install-k4.rar* attached to that post. Unrar it, and you'll have 2 files. Put *update_kite_0.0.1_install-k4.bin* on the flash root of your K4NT, and then go [HOME] -> [MENU] > Settings -> [MENU] > Update Your Kindle. After your Kindle restarts, proceed with step 3 above.

If this doesn't work for you, and you’re more of a savvy user, you can try starting it using ssh, going into librerator folder on your kindle and typing:
```
./librerator.sh /mnt/us/documents
```

Essentials
----------
The most common use scenario is this: you have some pdf (or djvu) file, but the text is too small to be read comfortably on the Kindle. There are usually large margins around the text that you don’t need on the kindle. You’d want the content of the page to occupy the whole width of the screen, which would make text larger, and much more comfortable to read. This is how you’d accomplish that with Librerator.

**[1]**. When you start Librerator, you’ll be in the FileChooser. Select the file you want to open using fiveway keys, and press enter (or fiveway center) to open the file.

**[2]**. If it was a PDF or DjVu file, you’ll be presented with a dialog that enables you to choose the reader you want to open it with - normal or reflow. You can select the reader you want using fiveway up and down. At the bottom of the dialog window, you’ll see options “Remember this Type(T)” and “Remember this File(F)”. You can select first option pressing “T” or fiveway left, and the second pressing “F” or fiveway right. If you select the “Remember this Type”, Librerator will remember your selection and use the reader you selected to open all future files of the same type. If you select “Remember this File”, it will remember your selection for this particular file, and ask you to select the reader again for other files you try to open. If you don’t select either, you’ll always be prompted to select the reader you want to use.

Differences between normal and reflow reader will be discussed later. Normal mode is faster, so for now select that.

**[3]**. Your file will open, and it will be zoomed out so that the whole page is visible on screen. If you want to make sure, you can press “A”, or use menu/zoom & rotate/fit-to-page.

Many pdf files don’t have defined bounding box (bbox), or they have it defined incorrectly, so it’s best to define it manually. Since first page is usually the cover, and the few pages after are table of contents etc, navigate to the page with normal text using next page/previous page buttons first, and then:

- Press Shift-X, or select Menu/Settings/Manually set BBox. A dialog saying “top left bbox” will appear. Press fiveway right and down, and you’ll see a crosshairs. You can change the step of moving them pressing Q for large, A for normal and Z for small on K3/KDX, and ScreenKB for small, Menu for normal and Home for large on K4NT.
- Move the crosshairs to the top left corner of the area you want selected. Press fiveway center.
- Do the same for the bottom right corner. When you press fiveway center, your selection will blink.

**[4]**. Many books have different margins for odd and even pages. In the previous step, you set BBox for one of them - it said which one in the “top left bbox” dialog. Press next page button, and repeat what you did in the previous step.

**[5]**. Navigate back to the page you want to start reading from, and then choose Menu/Zoom & Rotate/Fit-to-content-width (or press “S”) if it’s a one-column text. If it’s a two-column text, select Menu/Zoom & Rotate/2-column mode (or press “F”) instead.

You can now use next page/previous page buttons to read comfortably. Your settings are automatically saved, so you only need to do this once per book.

