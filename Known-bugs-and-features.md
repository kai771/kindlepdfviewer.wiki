# Known bugs and features

**- The latest version is Librerator R2.** If you have earlier version installed, please delete it before installing the newest one (on your Kindle, delete Librerator folder). There might be some changes in config files, and if you have old version of them, Librerator might fail to start.

**- bug: line spacing setting does not work for .epub**
It actually works on .epub, just not on all .epub. I don’t know why it doesn’t work on some of the .epub, but since it doesn’t work on same .epub in Cool Reader 3, I can only assume it’s some issue with CREngine. Nothing I can do about it.

**- feature: it should be a "bookmark deleted" message - requested by Iñigo**
I think waiting on “bookmark deleted” dialog would be annoying, especially since the user can clearly see that deleted bookmark disappeared under the cursor.

**- bug: with "ScreenKB - Home -> exit Librerator", in "book", it closes book if started by Kite - reported by Iñigo**
I don’t know why this happens, and since I don’t have K4NT, it’s hard for me even to try to fix it (even if I knew where to begin). Please use ScreenKB-Home-ScreenKB-Home to exit, or use Menu/Exit Librerator.

**- bug: if started from Kite, device will be unable to go to sleep - reported by Iñigo**
At first I thought that, similar to previous item, it might be caused by some incompatibility between Librerator and Kite. Now I think that it might be that K4NT handles going to sleep in a diffrent way from K3. I don't have K4NT, so I'm unlikely to fix this. If someone sends me the patch, I'll be glad to include it in the next release. However, I consider this low priority. Simply exit Librerator when you're not using it.

**- feature: configurable margins - requested by mayabtlalo, Iñigo**
I'm not really familiar with crengine api. If someone finds the needed functions and documents them, I might be able to add it to Librerator. However, I myself find the margins just right though. Really low priority.

**- feature: option to customize crereader header font size - requested by Iñigo**
I don’t think this is really needed, so I have no plans to add it for now. Try using different font. Tigran123 thinks that ideal font for this is Arial Narrow, but I can’t distribute that font. Default is Droid Sans Fallback, in order to support the highest amount of languages possible. You can add any font you like from your pc/mac to librerator/fonts folder on your Kindle.

**- feature: toggling crereader header on/off will cause reading position to drift backwards**
Because of the way how crengine handles representation of files in page mode, drift is unavoidable. It might be possible to do a workaround that would possition you at the same spot when you turn on, and then immediatelly turn off header, but it’s not that simple and I have no plans of fixing it for now. Compared to pdf/djvu files, you don’t lose anything if you keep header always on in epub/fb2/mobi files. The drift is quite predicatable - if you read without creheader, and then you turn it on just for a minute to see how much is there to the next chapter, when you turn it off you'll 99.99% of time only need to press pg_fwd once to be at the exactly same position as before you turned creheader on. Bear in mind, though, that turning creheader on/off requires the whole document to be reformated, which, depending on the book, can take quite a while. Try using info instead of crereader header.

**- feature: quick key shortcut for "enter" to avoid moving cursor to the "Ent" button? Home would be good. - requested by Iñigo**
You can move cursor all the way up and press fw_press. Although I agree that Home would be better, I think that this is good enough. (too lazy to change)

**- feature: when opening Librerator, I’d like it to open my last book**
This is actually present in KPV, and I removed it from Librerator wanting to simplify it. It is my opinion that only a few power users would use this, and that they would know how to add this by themselves. But, just in case someone needs it, you can find instructions [here](http://www.mobileread.com/forums/showpost.php?p=2374613&postcount=49).

**- bug: if you exit Librerator from a book, reading progress and other settings will not be saved - reported by hfpop** 
This is an annoying bug, but I don't think it's critical. As a workaround, close book first, and then exit Librerator from File Chooser. I'll fix it in the next release.
